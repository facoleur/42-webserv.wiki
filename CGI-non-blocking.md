# CGI: non-blocking (GPT5.1-Codex)

Hullow: I want to code a CGI for my HTTP web server, using fork(). How to make it non-blocking ? Also, I want to be able to compute a timeout for the server to Sdisconnect inactive clients and the also kill the CGI process in my server when that happens, or when there is a CGI timeout

GitHub Copilot: Treat the CGI like any other event-driven child: after `fork` the child duplicates the socket/pipe descriptors and `execve`s the script, while the parent immediately replaces the pipe ends with non-blocking descriptors (`fcntl` + `O_NONBLOCK`). Register those descriptors with the same `poll`/`kqueue` loop you already use for client sockets so the CGI output gets drained only when the kernel says it’s readable; when `poll` returns `EAGAIN` you simply stop reading until the next readiness event. Never `waitpid` in blocking mode—store each CGI PID alongside its pipes and use `waitpid(pid, &status, WNOHANG)` on every loop tick (or when you detect EOF on the pipes) so zombie cleanup never stalls the server.

Timeouts are just deadlines you attach to each activity. Keep one monotonic timestamp per client connection (last byte sent or received) plus one per CGI invocation (start time or last progress). On every loop iteration compare `now` against the smallest deadline: if `now - last_activity > client_timeout`, close the socket, mark the connection as dead, and—if a CGI PID is tied to it—send `SIGTERM`, start a short grace timer, and escalate to `SIGKILL` if the child still shows up in `waitpid(..., WNOHANG)` after the grace window. The same logic applies to CGI-specific limits: once `now - cgi_start > cgi_timeout`, terminate the child even if the client is still connected.

Intuition recap: make all CGI pipes non-blocking and integrate them into the same readiness-driven loop as sockets; track every PID plus its descriptors and clean them via `waitpid(..., WNOHANG)`; enforce liveness by storing deadlines per client/CGI and comparing them against a monotonic clock, killing sockets or child processes whose timers expire.

Hullow: could I make a watcher thread that checks if anything has timed out ?

GitHub Copilot: Yes, but treat it like a scheduling tool, not a crutch. A watcher thread can periodically compare the shared “deadline” timestamps you maintain per client/CGI against the current monotonic clock and then push cleanup actions (close socket, send SIGTERM/SIGKILL) onto a thread-safe queue the main loop consumes. That works, but it adds the usual baggage: you must protect every shared structure, make sure the watcher never blocks behind the main loop, and handle races where the main thread already cleaned up a client the watcher is about to kill. For a single-process event loop you usually get the same effect more simply by doing the timeout scan inside the loop itself—poll/kqueue already yields a natural heartbeat, so you can walk the deadline list after each pass without cross-thread coordination. Summary: a watcher thread is feasible but introduces locking and race complexity; if your main loop already wakes frequently, keep timeout enforcement inside that loop for fewer moving parts.

Hullow: do I have to use a watcher thread ? What is the simplest and if possible, most fail-proof approach (simplest is the priority) ?

GitHub Copilot: No, you don’t need a watcher thread. The simplest, most reliable setup is to keep everything inside your existing event loop: every time the loop wakes, you already touch all registered file descriptors, so piggyback a timeout pass right there. Store a “deadline” per client and per CGI; after each `poll`/`kqueue` cycle grab `now` from a monotonic clock, compare it to the deadlines, and immediately close stale sockets or send SIGTERM/SIGKILL to late CGI children. Because the loop already owns every descriptor, this approach avoids extra threads, extra locking, and any races over who kills what—so it’s both the least code and the least failure-prone.

**Intuition recap:** timeouts just need a clock tick and ownership; the main loop already provides both, so keep the bookkeeping there and you eliminate watcher-thread complexity entirely.

Hullow: How can I test timeouts ? given that to test my server I use printf `'<HTTP_REQUEST>' | nc localhost 8080` or curl, which sends a request and (I think) an EOF, leading to my server sending a response before disconnecting ?

GitHub Copilot: `printf … | nc` and plain `curl` both close their stdout as soon as they finish sending bytes, so your server immediately sees EOF and naturally tears the connection down—no way to exercise inactivity timers. To test idle timeouts you need a client that keeps the TCP socket open while pausing between bytes:

1. **Hold the socket open manually.** Run `nc localhost 8080`, type the request line, wait longer than your timeout before finishing the headers (or before sending the blank line). Because you never close stdin, the kernel won’t emit EOF, so the server must rely on its inactivity clock.

2. **Scripted slow sender.** Use a tiny tool that writes a byte, sleeps, writes another byte (e.g., `python -c "import time,sys; s='GET / HTTP/1.1\\r\\nHost: x\\r\\n';\nfor ch in s: sys.stdout.write(ch); sys.stdout.flush(); time.sleep(5)\n"` piped into `nc -N localhost 8080`). This creates deterministic gaps exceeding your timeout.

3. **Persistent client for keep-alive.** After the first response, leave the connection open (`nc` without piping, `curl --raw --no-buffer --http1.1 --header 'Connection: keep-alive' --limit-rate 1b`). Then stop sending new requests; the server should close it once the idle timer fires.

4. **CGI timeout test.** Launch a CGI script that `sleep`s longer than the allowed runtime (or blocks on reading stdin). Trigger it via the same persistent client; when the CGI timer expires, the server should kill the child and flush/close the socket.

**Intuition recap:** EOF arrives only when the client closes its side; timeout logic is meant to act before that. So craft clients that simply stop sending data while leaving the socket open (manual `nc`, slow-writer scripts, or lingering keep-alive requests) and pair them with deliberately slow CGI handlers to confirm both connection- and CGI-level deadlines fire as intended.

Hullow: all right. I suppose I should be able to handle mutliple CGI requests from a given client, in general ?

GitHub Copilot: Yes. Once you allow keep‑alive connections, a single client—that is, one TCP socket—can pipeline several HTTP requests over the same link, and each request may trigger its own CGI process. Treat every request/CGI pair as an independent “transaction” hung off the same connection record: the socket drives request parsing, while each completed request spawns its CGI child and attaches the child’s pipes to the global event loop. Ensure you serialize responses per RFC (no interleaving) and apply both per-connection and per-CGI deadlines so one long-running child doesn’t block the rest.  

**Intuition recap:** a connection is just a transport channel; HTTP permits multiple sequential requests on it, so your server must juggle distinct CGI lifecycles while still respecting ordering and timeout guarantees for that single client.

Hullow: I'm trying to understand the code my friend (working on the school web server project with me) wrote. I believe it's not entirely functional. All requests are handled in RequestRouter::route(), which generates a response for each request. route() may call handleCgi(), which in turn may call executeCgi().

Can you read the code and help me understand the high-level picture of what's happening and whether that's appropriate in general for a (minimalist) HTTP web server ?

GitHub Copilot: `route()` is the single decision gate: it validates the parsed `Request`, maps it to the best `LocationConfig`, builds the filesystem path, rejects disallowed methods, and then dispatches either static handlers (GET/POST/DELETE) or the CGI path. That’s acceptable for a minimal server as long as parsing and socket I/O happen elsewhere; `route()` merely translates a fully-read HTTP request into a `Response`.

Static handlers do the expected work—resolve directories, find index files, autoindex if enabled, perform uploads/deletes—but they all run synchronously and assume the requested resource already exists on disk. Nothing here streams data or overlaps work; every request blocks this thread until the handler finishes. That’s fine for a teaching project but doesn’t scale if you keep many sockets open simultaneously.

For CGI, the flow is `handleCgi()` → `executeCgi()`. `handleCgi()` enforces sandbox rules (path under `root`, file readable, interpreter known) and then delegates. `executeCgi()` builds CGI environment variables, spawns the interpreter via `fork/execve`, pipes the HTTP request body into the child’s stdin, reads its stdout to completion, parses headers, and returns the collected body/headers/status. This is the classic synchronous CGI pattern—simple but blocking: the server waits for the child to finish before touching any other request, and it only notices hung scripts through the blocking `waitpid`. No timeouts, no non-blocking pipes, no streaming backpressure control.

High-level assessment: the architecture is coherent for a single-thread, one-request-at-a-time web server—parse request, build response, optionally fork a CGI, return. It’s appropriate as a minimal baseline, but you’d need to integrate this logic into an event loop (non-blocking sockets/pipes, per-request state) before it can serve multiple clients concurrently or enforce the idle/CGI timeouts you want. Intuition summary: `route()` orchestrates synchronous handlers; static responses just read files, CGI responses fork a child and capture its stdout; everything is blocking, so concurrency and timeout enforcement will require restructuring around non-blocking I/O or an event-driven loop.

Hullow: We need to make the CGI pattern non-blocking (see project description). We do this for sockets but nothing for the CGI

GitHub Copilot: Right now `executeCgi()` is fully blocking: after `fork()` the parent performs a blocking write of the whole request body into the child’s stdin, then a blocking read loop on the child’s stdout, then a blocking `waitpid()`. That violates the project rule that every potentially waiting file descriptor (pipes count) must be driven by the same non-blocking poll loop as client sockets.

Minimal fix plan:

1. **Create per-CGI state objects** that hold the child PID, stdin/stdout pipe FDs set to `O_NONBLOCK`, buffers for pending body bytes to write and collected CGI output, plus timestamps for CGI deadlines. Store them in your `ClientContext` (one per outstanding request).

2. **Integrate the CGI pipes into the main `poll()` set.** After `fork()`, register the child stdin FD for `POLLOUT` until the request body buffer is empty, and the stdout FD for `POLLIN` until EOF. Never call `write`/`read` unless the corresponding `pollfd` reports readiness, and handle `EAGAIN` by simply waiting for the next event.

3. **Stream output back to the client buffer.** As you drain the CGI stdout pipe, accumulate data until you’ve seen the CGI header terminator; parse headers, then feed the remaining body bytes directly into the client’s `write_buffer`, so responses obey the same POLLOUT-driven sending path as static files.

4. **Use non-blocking `waitpid`.** On every loop tick call `waitpid(pid, &status, WNOHANG)` for running CGIs; when it returns finished, finalize the response or treat non-zero exits/timeouts as `502`.

5. **Tie timeouts into existing clock checks.** The existing `checkTimeouts()` already tracks `last_activity` per client; extend it with CGI-specific deadlines so a stalled child triggers `SIGTERM`/`SIGKILL`, socket closure, and cleanup of the CGI state.

Intuition recap: pipes behave like sockets—set them non-blocking, manage them via the same `poll()` loop, keep per-CGI state machines that advance only when the kernel signals readiness, and rely on periodic deadline checks plus `waitpid(..., WNOHANG)` to reap children without ever blocking the event loop.

Hullow: So do I have to add the CGI child processes to the fd's surveilled by poll ? To me that doesn't make so much sense because it's internal to my server, not communicating with the outside world; no sockets involved.

Also, help me generate basic but varied CGI-containing HTTP requests to test this: you may provide the code

GitHub Copilot: Pipes are file descriptors just like sockets; the kernel doesn’t care whether the peer is a remote browser or a forked child. As soon as you `write()` a large request body into the CGI’s stdin or `read()` its stdout, the call can block waiting for the child to consume/produce more data. That stall freezes your entire event loop, which defeats the whole point of making the server non-blocking. By setting both pipe ends to `O_NONBLOCK` and registering them with `poll`, you only touch a CGI FD when the kernel signals it’s ready, keeping the main loop responsive while the child runs. So yes: every CGI stdin/stdout FD that the parent owns belongs in the same `pollfd` set next to client sockets, even though the communication stays inside your process—otherwise you can’t enforce timeouts or fairness.

### Sample CGI requests to exercise the flow
Each snippet keeps the TCP socket open long enough to observe your timeout/CGI handling.

````bash
# Simple GET hitting a CGI script with a query string
curl --http1.1 --no-buffer \
     "http://localhost:8080/cgi-bin/echo.py?name=alice&count=3"

# POST with a body to stress stdin piping
curl --http1.1 --no-buffer \
     -H "Content-Type: application/x-www-form-urlencoded" \
     -d "username=bob&message=hello+world" \
     "http://localhost:8080/cgi-bin/form_handler.php"

# Slow sender to trigger connection timeout before CGI finishes
python - <<'PY' | nc -N localhost 8080
import sys,time
req = "POST /cgi-bin/slow.py HTTP/1.1\r\nHost: localhost\r\nContent-Length: 5\r\n\r\nhello"
for ch in req:
    sys.stdout.write(ch); sys.stdout.flush()
    time.sleep(1)
PY

# Keep-alive client firing two CGI requests on the same socket
{
  printf 'GET /cgi-bin/info.py HTTP/1.1\r\nHost: localhost\r\nConnection: keep-alive\r\n\r\n'
  sleep 2
  printf 'GET /cgi-bin/time.py HTTP/1.1\r\nHost: localhost\r\nConnection: close\r\n\r\n'
} | nc -N localhost 8080

# CGI timeout test: script sleeps 10s, server limit set to 3s
curl --http1.1 --no-buffer \
     "http://localhost:8080/cgi-bin/sleep10.py"
````

**Intuition recap:** even “internal” CGI pipes are kernel-backed FDs, so a purely non-blocking server must treat them with the same poll-driven discipline as client sockets; testing that behavior requires clients that keep connections open, send bodies slowly, reuse keep-alive sockets, and invoke long-running scripts to confirm both connection and CGI deadlines trip exactly when expected.

Hullow: are you sure this is required for a minimalist server as described in the project description ?

GitHub Copilot: Yes. The subject explicitly says *any I/O that can wait for data (sockets, pipes/FIFOs, etc.) must be non‑blocking and driven by a single poll()*; they even warn that issuing read/write without prior readiness on such descriptors yields a grade of 0. CGI pipes are exactly those “pipes,” so a minimalist server that forks CGIs still has to put the child’s stdin/stdout FDs into the same poll set; otherwise you violate the mandatory non‑blocking rule and lose compliance.

**Intuition recap:** as soon as you fork a CGI you’re talking through kernel pipes, and the spec treats those just like client sockets: non‑blocking plus one poll loop. Skipping that isn’t optional, even for the simplest server.

Hullow: Regarding making the CGI non-blocking in practice

"Right now executeCgi() is fully blocking: after fork() the parent performs a blocking write of the whole request body into the child’s stdin, then a blocking read loop on the child’s stdout, then a blocking waitpid(). That violates the project rule that every potentially waiting file descriptor (pipes count) must be driven by the same non-blocking poll loop as client sockets.

Minimal fix plan:

Create per-CGI state objects that hold the child PID, stdin/stdout pipe FDs set to O_NONBLOCK, buffers for pending body bytes to write and collected CGI output, plus timestamps for CGI deadlines. Store them in your ClientContext (one per outstanding request).

Integrate the CGI pipes into the main poll() set. After fork(), register the child stdin FD for POLLOUT until the request body buffer is empty, and the stdout FD for POLLIN until EOF. Never call write/read unless the corresponding pollfd reports readiness, and handle EAGAIN by simply waiting for the next event.

Stream output back to the client buffer. As you drain the CGI stdout pipe, accumulate data until you’ve seen the CGI header terminator; parse headers, then feed the remaining body bytes directly into the client’s write_buffer, so responses obey the same POLLOUT-driven sending path as static files.

Use non-blocking waitpid. On every loop tick call waitpid(pid, &status, WNOHANG) for running CGIs; when it returns finished, finalize the response or treat non-zero exits/timeouts as 502.

Tie timeouts into existing clock checks. The existing checkTimeouts() already tracks last_activity per client; extend it with CGI-specific deadlines so a stalled child triggers SIGTERM/SIGKILL, socket closure, and cleanup of the CGI state.

Intuition recap: pipes behave like sockets—set them non-blocking, manage them via the same poll() loop, keep per-CGI state machines that advance only when the kernel signals readiness, and rely on periodic deadline checks plus waitpid(..., WNOHANG) to reap children without ever blocking the event loop.

Intuition recap: pipes behave like sockets—set them non-blocking, manage them via the same poll() loop, keep per-CGI state machines that advance only when the kernel signals readiness, and rely on periodic deadline checks plus waitpid(..., WNOHANG) to reap children without ever blocking the event loop."

My analysis:
I believe this leads to a rework of my code structure, given that currently, Server::handle_requests() calls RequestRouter::route(), which itself calls RequestRouter::handleCgi().

The way I understand it, the server in its non-blocking version will still need to handleCgi() by setting up pipes and forking the main process; at that point, it will store the stdinPipe and stdoutPipe fd's in a CGIState class, which should to be stored, I think, in a Request object rather than in a ClientContext object, given that a CGI environment is linked to a specific requests (and is retrievable from a ClientContext object which itself contains a queue of Request objects).

In the main server loop Server::run(), there should be another if statement within the `if (pfds[i].revents & POLLIN)` block to check whether a CGI pipe is ready to read; and within the `if (pfds[i].revents & POLLOUT)` block, there should be an if statement to check whether a CGI pipe is ready to be written into.

Questions:
Does my description of what must be implemented make sense ? If not, how exactly and why ?

Furthermore, two things remain unclear to me:
1. how to appropriately add a pollfd to the structure of pollfds ?
2. are handle_requests() and route() problematic in their current form and need to change fundamentally ? I wonder because in the CGI-non-blocking version, I believe they would be called multiple times on the same request if that request contains a CGI script, and this could be confusing or bad code.

Think very hard before answering

GitHub Copilot: You’re right that the current synchronous flow (`handle_requests()` → `route()` → `handleCgi()` → `executeCgi()`) can’t simply be wrapped in a few `fcntl()` calls; you need a deeper restructuring so that CGI progress is driven by the same poll loop as sockets. Key points:

1. **Where CGI state lives.** Tying a CGI child to the `Request` object is natural because each HTTP request may spawn at most one CGI instance, and `ClientContext` already queues requests. The important part is that the server’s event loop can reach the CGI pipes quickly, so it needs a registry mapping pipe FDs to their owning request/client. Whether you put the `CGIState` inside the request or inside the client doesn’t matter as long as the loop can look up “which CGI state corresponds to this `pollfd` index.” Many implementations maintain a map `fd → CGIState*` plus a pointer from the request to that state.

2. **How poll integration works.** A `pollfd` is just `{fd, events, revents}`. When you create CGI pipes, set both ends non-blocking, then append two entries to the poll array (stdin `POLLOUT`, stdout `POLLIN`). You already keep a `pfds` array capped at `MAX_EVENTS`; reuse the same insertion logic you use for new client sockets: place the new FD at `pfds[nfds]`, set the desired events, then increment `nfds`. Later, when that FD fires, you look it up in your FD→state map, advance the CGI state machine, and if the pipe reaches EOF or the body is fully written, mark that `pollfd` slot free by swapping with the last active entry (same trick as `disconnect_client`). So yes, you “add a pollfd” exactly like you add a client socket; the only difference is the owner is a CGI child rather than a browser.

3. **Re-entrancy of handlers.** `handle_requests()` and `route()` currently assume a request is handled to completion in one shot and that `route()` returns a ready-to-serialize `Response`. Once CGI becomes asynchronous, that assumption breaks: the first pass through `route()` can identify “this is CGI,” spawn the child, and then *pause*—you can’t finalize the `Response` until the child finishes. A common pattern is to let `route()` build a “request state” object describing what still needs to happen (e.g., `RequestState::STATIC_DONE`, `RequestState::CGI_RUNNING`). When the CGI pipes finally produce headers and body, you finish populating the `Response` and push it into `write_buffer`. In other words, `handle_requests()` can enqueue the request, but instead of appending serialized bytes immediately, it marks the connection as waiting on CGI output and exits. Later, when the poll loop signals the CGI stdout, you resume that request, parse headers, and only then append to `write_buffer`. So yes, `handle_requests()` and `route()` must evolve from “pure function returning a response” into “state machine steps”; without that change you’d either re-run `route()` (duplicating work and hitting undefined behavior) or remain stuck waiting synchronously. That’s the fundamental reason the structure must change.

Intuition recap: every descriptor—socket or pipe—feeds the same readiness loop, so CGI pipes must sit in the poll set with bookkeeping mapping FDs back to their request. That forces `route()`/`handle_requests()` to become stateful: they kick off CGI work once, then pause until the poll loop says the child’s pipes are ready, at which point they resume and finalize the response.

Hullow: Thank you for the response. Follow-up questions:

- where and how exactly to add pollfds to the array when starting a new CGI ? For instance, I was wondering whether I should pass the struct of pollfds and int &nfds down to route() and handleCgi(), which is straightforward but maybe a bit heavy-handed. What approach would you recommand for simplicity of implementation from where I am now ?

- tell me more about the RequestState object design pattern. could it not simply be a variable _requestState in a Request object ? How do you propose to change the structure of handle_requests() and/or (is a change to both really needed ?) route() to evolve them from “pure function returning a response” into “state machine steps” ?

GitHub Copilot: Push the CGI FDs into `pfds` at the server layer, not deep inside `RequestRouter`. The router’s job is to decide what needs to happen (static file vs. CGI) and to return enough metadata so the event loop can register new descriptors. Passing the entire `pfds` array and `nfds` down into `route()` couples your HTTP logic to the multiplexing internals and makes unit testing impossible. Instead, let `route()` return a “start CGI” instruction (e.g., a struct describing interpreter, script path, env, body pointer). `handle_requests()` (which already runs in the server context) can detect that instruction, call a helper like `Server::launchCgi(ClientContext&, const CgiPlan&)`, and that helper receives the poll array plus `nfds`. That keeps the poll bookkeeping localized where it already happens for sockets: `launchCgi` creates pipes, sets `O_NONBLOCK`, inserts two entries into `pfds[nfds++]`, and records `fd → CGIState*` so the main loop knows which child each descriptor belongs to. Simplicity comes from reusing the same insertion/removal logic you already use when accepting clients, and avoiding deep parameter threading.

For the state machine, give each queued request a `RequestState` enum (e.g., `PENDING`, `READY_STATIC`, `CGI_START`, `CGI_STREAMING`, `DONE`). Whether it’s a standalone class or just a field inside `Request` is an implementation detail; embedding it in `Request` is fine because the state belongs to that specific HTTP transaction. The important part is that `handle_requests()` stops trying to drain the whole queue in one go. Instead, it should:

1. Peek at the front request.
2. If its state is `PENDING`, run the routing logic once. Static responses can immediately move to `DONE` and append bytes, but CGI responses transition to `CGI_START` with an attached `CGIState` pointer.
3. When a CGI pipe becomes readable/writable, the main loop advances that request’s state (`CGI_STREAMING`) by draining/writing the pipe. Once headers and body are ready, flip the state to `DONE` and let the normal send path serialize the response.
4. Only pop the request when `DONE`.

This means `route()` itself remains mostly pure but returns either a finished `Response` or a “CGI plan”; the mutation happens in `handle_requests()` as it updates the request’s `_requestState`. Without this per-request state, you’d rerun `route()` every time a pipe fires, redoing filesystem checks and risking double-writes. With it, each request progresses monotonically through clear stages driven by the poll loop.

**Intuition recap:** keep poll management inside the server loop, so `route()` merely describes work and the loop owns every FD; give each request an explicit state flag so you transition from “parsed” to “CGI running” to “response ready” without re-entering blocking code. This keeps the design minimal yet satisfies the project’s non-blocking CGI requirement.

Hullow: My follow-up questions:

- wouldn't it be simpler to start the CGI directly in handleCgi(), and return a struct to route() containing the relevant information, which can then return that struct to handle_requests() or store it and set a flag that is then checked in handle_requests() or in run() ?

- regarding Request states:
1. where should it be changed from to CGI_STREAMING ? in route() ? and why have a state CGI_STREAMING if we immediately read or write ? is it because of the reading/writing loop in the Cgi handler ? Is it ok to loop without going through poll before each individual read or write ?

2. so CGI_START is set right after we forked before any new poll(), correct ?


GitHub Copilot: Treat `RequestRouter::handleCgi()` as the place that *decides* a CGI is needed, but keep the actual fork/poll bookkeeping in the server layer. The router can return a lightweight “CGI plan” struct (resolved path, interpreter, env, request body span). `handle_requests()` receives that plan, calls a `Server::launchCgi()` helper that owns `pfds`, registers the child pipes, and stores the resulting `CgiState` pointer inside the request. This keeps poll management centralized and avoids threading the `pfds` array through every routing call while still letting the router stay declarative.

For request states: set `state = CGI_START` immediately after `handleCgi()` returns the plan and before you re-enter the poll loop. Once `launchCgi()` has forked, made the pipes non-blocking, and registered the FDs, flip the state to `CGI_STREAMING`; from that point on, the only time you read or write the pipes is when their pollfd fires. You never spin in a manual loop between reads/writes—each readiness notification advances the state machine a little (write remaining body chunk, read new stdout bytes, parse headers). `CGI_STREAMING` therefore means “the child is running and progress now depends on poll events,” which is distinct from `CGI_START` (“pipes created but no data moved yet”) and `DONE`.  

**Intuition recap:** let the router specify *what* to run while the server loop owns *how* to multiplex it; give each request an explicit state that says whether it’s waiting for CGI setup, streaming via poll-driven pipes, or finished, so every read/write still obeys the single non-blocking event loop mandate.

Hullow: More follow-up questions:

- for the enum requestState, is READY_STATIC really necessary ? can't it be covered by DONE ?

- Do I really need to store a pointer to CgiState in Request ? Why not a reference instead ?

GitHub Copilot: READY_STATIC isn’t mandatory, but it helps when static responses are prepared incrementally. If your static path still produces the serialized bytes synchronously in one pass, you can jump straight to DONE; READY_STATIC only earns its keep if you ever stage the response (e.g., file mapped but not yet queued, or you want to delay writing until the socket becomes writable). Minimal setup: `PENDING → (STATIC_DONE or CGI_START) → CGI_STREAMING → DONE`; just ensure each transition illustrates a distinct control handoff.

Use a pointer for `CgiState` because the association is optional and late-bound. A reference must be bound at construction and can never be null or re-seated; that makes it impossible to express “no CGI for this request yet” or to tear down/reassign the state after the child exits. A raw pointer (or smart pointer if you later wrap it) lets you store `NULL` until `launchCgi()` finishes, reassign it if the request is reused, and clear it when the CGI completes—all of which fit the life cycle you described.

**Intuition recap:** trim the state enum to the minimum set of distinct phases you actually observe; add READY_STATIC only if it captures a real waiting condition. Keep CGI ownership pointer-like so you can represent “no child attached” and change the target dynamically, which references can’t express.

Hullow: Follow-ups:

- Is it necessary to stage the response ? Can't I just add responses to the write_buffer in order of their being completed (i.e. DONE) ?

- Can you recapitulate what should be stored in the CGIState ? And how to distinguish between a stdin fd and a stdout fd ? And how to do the fd->CGIState* mapping in more concrete terms ?

- After creating pipes, do we set O_NONBLOCK with fcntl() ?

GitHub Copilot: You can keep the write buffer simple: only enqueue bytes once a request hits DONE, maintaining strict FIFO ordering per connection; there’s no need to stage anything earlier.  

A usable `CGIState` should hold at least: child PID, stdin/out pipe FDs, offsets into the request body (what remains to write), buffers for stdout data (until headers parsed), parsed header map/status info, and timestamps for CGI-specific timeouts. To distinguish pipe roles, store them explicitly (`stdinFd`, `stdoutFd`) plus booleans like `stdinClosed`; when you register the FDs with `poll`, accompany each `pollfd` index with metadata: either keep a `std::map<int, CGIState*>` where the key is the FD, or maintain a parallel array of structs `{fd, role, statePtr}` so when `pfds[i]` fires you immediately know which state and which direction to service.  

Yes—right after `pipe()`, call `fcntl(fd, F_SETFL, O_NONBLOCK)` (and preserve existing flags via `fcntl(fd, F_GETFL)` first) on every end the parent will touch; otherwise a slow CGI would still block the entire loop.

Hullow: Important question: how should I manage POLLOUT now ? I believe that:

1. In Server::run(), I thought I'd go with adding an if within the `if (pfds[i].revents & POLLOUT) { }` block, but it seems like you suggested me to do this part of writing to the CGI child in handle_requests(). Now I am confused, I want to code something that is a minimum clear and I like the idea of keeping my POLLOUT check in the main server loop run().

2. currently, I set pfd.events to POLLOUT at the end of handle_requests, but I suppose this has to change given the difference in handling a CGI write pipe fd to a socketFd.

Other question:

is it really necessary to make pfds server-level ? I suppose it would be sense and make things simpler, but I don't want to change too much due to a desire to hand in the project soon and also not do to many changes to avoid merge conflicts with my teammates (and confusing them with a too-deep refactor)

GitHub Copilot: 1. Keep the POLLOUT handling inside `Server::run()`. That loop already owns every descriptor, so let it branch based on what the FD represents: client socket → `sendResponses`, CGI stdin → “drain request body into child”, CGI stdout → “pull child output and feed response buffer”. You just need a lookup table (e.g., `std::map<int, CgiPipeRole>`) so the poll loop can tell at a glance which handler to invoke. `handle_requests()` should merely enqueue work; it shouldn’t drive any read/write itself once the CGI is running.

2. Stop blanket-switching a client socket’s `events` to `POLLOUT` at the end of `handle_requests()`. Instead, set `POLLIN` by default and only add `POLLOUT` on that socket when `write_buffer` becomes non-empty. For CGI pipes you control their poll interest independently: stdin pipe stays `POLLOUT` while there’s unsent body data; stdout pipe stays `POLLIN` until EOF. This avoids conflating “client ready to send response” with “CGI pipe needs service.”

Regarding `pfds`: they already live at the server level, which is ideal. You don’t need a wholesale refactor—just extend the existing arrays/maps to include CGI descriptors. Accepting new FDs, swapping them out on removal, and updating `nfds` is identical whether the FD is a socket or a pipe. So keeping `pfds` centralized isn’t extra work; it simply reuses the mechanism you’ve already built.

**Intuition recap:** the main poll loop remains the single traffic cop; you just teach it to recognize CGI pipe FDs versus client sockets and call the right helper. `handle_requests()` becomes purely a state enqueuer, and you only flag client sockets for POLLOUT when their response buffer actually holds bytes, while CGI pipes manage their own poll interest. This preserves your current structure with minimal disruption.

Hullow: What do you mean by "keeping pfds centralized" ? I thought server level meant in the Server class as an attribute.

GitHub Copilot: By “keep `pfds` centralized” I only meant “let the `Server` object remain the single owner that creates, updates, and tears down every `pollfd` entry,” as it already does inside `run()`. You don’t need to expose the array globally or pass references deep into routing code—just keep the existing pattern where `run()`, `handleNewConnection()`, `disconnect_client()`, etc., mutate `pfds` and `nfds`. CGI integration should reuse that same layer: when a request needs a CGI, `Server::launchCgi()` (or a similar helper) adds the new pipe FDs to the array right there, so the rest of the system still treats `pfds` as “the server’s centralized poll bookkeeping.” This avoids scattering poll management across routers or request objects while leaving the array exactly where it lives today—inside the server loop.