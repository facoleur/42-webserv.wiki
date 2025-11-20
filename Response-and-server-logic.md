# Response handling in the server

## Question to Claude
> How do I handle writing a response to the client ? I need to check revents for POLLOUT, or something ? Help me understand everything at stake here
______
<br>

## Answer:

## The Write Problem: Why You Can't Just `write()` Immediately

Here's the fundamental issue: **sockets have limited buffer space**.

When you call `write(cfd, data, size)`, the kernel doesn't magically teleport bytes to the browser. It:

1. **Copies your data into the socket's send buffer** (a kernel-managed queue)
2. **Sends chunks over the network** as TCP permits
3. **Returns immediately** (non-blocking socket)

### What Can Go Wrong

```
Your buffer:     [10,000 bytes of HTTP response]
Socket buffer:   [2,048 bytes available]

write(cfd, response, 10000)
→ Returns 2048 (only wrote that much!)
→ 7,952 bytes left unsent
```

If you ignore the return value and close the connection, **you cut off the response mid-stream**. The browser receives a truncated file.

---

## The Two Strategies

### Strategy 1: Blocking Writes (Simple but Wrong Here)

In a **blocking** socket:
```
write(cfd, data, 10000);  // Blocks until all 10k bytes queued
```

This pauses your entire event loop. While waiting for this slow client's buffer to drain, you **can't accept new connections or read from other clients**. Everyone hangs.

### Strategy 2: Non-Blocking + POLLOUT (Correct)

Your socket is `O_NONBLOCK`, so `write()` returns immediately with "how much I actually buffered."

**The dance**:
1. Try to write
2. If it returns less than you sent → **socket buffer is full**
3. Store the remaining bytes somewhere
4. Tell `poll()` to watch for **POLLOUT** (buffer has space now)
5. When POLLOUT triggers → resume writing

---

## Why POLLOUT Exists

**POLLIN**: "This socket has data to read"  
**POLLOUT**: "This socket's send buffer has space—you can write without blocking"

Fresh sockets start writable (buffer empty), but after sending large responses, they fill up. POLLOUT tells you when to retry.

---

## The State Machine You Need

Each client socket has **three phases**:

### Phase 1: Reading Request
```
pfds[i].events = POLLIN
→ Wait for browser to send HTTP request
→ read() until you have complete request
```

### Phase 2: Writing Response
```
pfds[i].events = POLLOUT  // Switch!
→ Generate HTTP response
→ write() as much as possible
→ If write() returns < total size:
    - Store leftover bytes in ClientContext
    - Keep POLLOUT set
→ If write() sent everything:
    - close(cfd) or switch back to POLLIN (HTTP/1.1 Keep-Alive)
```

### Phase 3: Keep-Alive (HTTP/1.1 only)
```
pfds[i].events = POLLIN  // Reset to reading
→ Wait for next request on same connection
```

---

## Concrete Breakdown for Your Code

### Current Flow (Broken)
```cpp
if (pfds[i].revents & POLLIN) {
    read(cfd, ...);
    handle_requests(...);  // Generates response
    
    // ❌ Response only printed to stdout
    // ❌ No write() to socket
    // ❌ Connection stays open forever
}
```

### What Should Happen

**Option A: Simple (No Partial Writes)**

If your responses are small (< 64KB typically), just write once and close:

```cpp
if (pfds[i].revents & POLLIN) {
    read(cfd, ...);
    
    std::string response = generate_response(...);
    ssize_t sent = write(cfd, response.c_str(), response.size());
    
    if (sent == response.size()) {
        close(cfd);  // All sent, done
    } else {
        // Handle partial write (see Option B)
    }
}
```

**Option B: Robust (Handle Large Responses)**

Store unsent data in `ClientContext`:

```cpp
struct ClientContext {
    RequestParser req_parser;
    std::queue<Request> requests;
    std::string response_buffer;  // ← Add this
    size_t bytes_sent;            // ← Track progress
};
```

Then:

```cpp
// After parsing request
if (ps == REQ_PARSE_COMPLETE) {
    context[cfd].response_buffer = generate_response(...);
    context[cfd].bytes_sent = 0;
    pfds[i].events = POLLOUT;  // Switch to write mode
}

// New block to handle writing
if (pfds[i].revents & POLLOUT) {
    ClientContext& ctx = context[cfd];
    size_t remaining = ctx.response_buffer.size() - ctx.bytes_sent;
    
    ssize_t sent = write(cfd, 
                        ctx.response_buffer.c_str() + ctx.bytes_sent,
                        remaining);
    
    if (sent > 0) {
        ctx.bytes_sent += sent;
    }
    
    if (ctx.bytes_sent == ctx.response_buffer.size()) {
        // All sent!
        close(cfd);
        // Or for Keep-Alive: pfds[i].events = POLLIN;
    }
    // If sent < remaining, POLLOUT stays set, we'll retry next poll()
}
```

---

## Why Your Current Code Hangs

You never switch to `POLLOUT` or call `write(cfd, ...)`. The sequence is:

1. Browser sends request → POLLIN triggers
2. You read it, parse it, **print to stdout**
3. Browser waits for response...
4. You wait for more POLLIN events...
5. ∞ deadlock

The browser sees an open connection with no data arriving. `nc` waits indefinitely.

---

## The Minimal Fix for Testing

Since you're just testing parsing with mock responses, the simplest approach:

1. After parsing completes successfully
2. Generate response string
3. `write(cfd, response.c_str(), response.size())`
4. `close(cfd)` immediately

This works for small responses where `write()` will likely send everything in one call. For production (large files, slow clients), you'd need the full state machine with POLLOUT.

---

## Summary: The Intuition

**Reading** (POLLIN) and **writing** (POLLOUT) are **separate phases** because:

- Reading is **pull**: you wait for data to arrive
- Writing is **push**: you wait for buffer space to drain

You can't do both simultaneously in your event loop—you toggle `pfds[i].events` between them based on what the socket needs next.

**Mental model**: 
- POLLIN = "client is talking, listen"
- POLLOUT = "client is ready to listen, talk"

Most servers spend 99% of time in POLLIN (waiting for requests). POLLOUT only matters when:
- Sending huge responses (video files, downloads)
- Client has slow connection (buffer fills faster than network drains it)

For your HTTP/1.0 `nc` test, one `write()` + `close()` will work because the buffer is empty and the response is tiny. But understanding POLLOUT prepares you for real-world scenarios where a single `write()` isn't enough.

***********************
***********************

## Body in response ([RFC 7230 - (HTTP/1.1) Message Syntax and Routing](https://www.rfc-editor.org/rfc/rfc7230#section-3.3))
> The presence of a message body in a response depends on both the request method to which it is responding and the response status code (Section 3.1.2).  Responses to the HEAD request method (Section 4.3.2 of [RFC7231]) never include a message body because the associated response header fields (e.g., Transfer-Encoding, Content-Length, etc.), if present, indicate only what their values would have been if the request method had been GET (Section 4.3.1 of [RFC7231]). 2xx (Successful) responses to a CONNECT request method (Section 4.3.6 of [RFC7231]) switch to tunnel mode instead of having a message body.
> **All 1xx (Informational), 204 (No Content), and 304 (Not Modified) responses do not include a message body.  All other responses do include a message body, although the body might be of zero length.**