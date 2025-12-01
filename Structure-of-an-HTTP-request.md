# Structure of an HTTP request

## To clarify
- CRLF: see "Components" => only CRLF or alternatives too ? => tfrily: see RFC 9111 () and 9110 (HTTP semantics)
- Source of truth for body in GET: Content-Length ?

## HTTP request structure (Mozilla)
Following [A typical HTTP session - Mozilla](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Session) and [HTTP headers](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers) and [HTTP/1.1](https://www.w3.org/Protocols/rfc2616/rfc2616-sec9.html#sec9.7)

### Components
Text directives separated by CR LF (carriage return – ASCII 13 + line feed – ASCII 10 (nl on OS X))

HTTP/1.0:
> Media subtypes of the "text" type use CRLF as the text line break when in canonical form. However, HTTP allows the transport of text media with plain CR or LF alone representing a line break when used consistently within the Entity-Body. HTTP applications must accept CRLF, bare CR, and bare LF as being representative of a line break in text media received via HTTP.

#### Implementation
**=> only handle CRLF**

### Block 1: First line
- Request method (GET, POST, DELETE or UNKNOWN in our case)
- path of the document, as an absolute URL without the protocol or domain name
- HTTP protocol version

### Block 2: Headers (multiple lines)
- information on what type of data is appropriate (e.g. language, MIME types, etc.), or other data altering its behavior (e.g. not sending an answer if it is already cached)
- ends with an empty line
- in HTTP/1.X, a header is a case-insensitive name followed by a colon, then optional whitespace which will be ignored, and finally by its values (e.g. `Allow: POST`)
- in HTTP/2 and above, headers are displayed in lowercase when viewed in developer tools (..)

### Block 3: Data block (optional)
- May contain further data; mainly used by POST
- If used by GET or DELETE => error

## General structure
The class `Request` has:
- a method : GET, POST, DELETE, UNKNOWN
- a path : /index.html (absolute URL without the protocol or domain name)
- a query string: ?q=webserv&lang=en (optional, parsed by the CGI)
- an HTTP protocol version: HTTP/1.1
- a set of headers, which can have duplicates (n.b.: careful with case-insensitivity)
- a body (only for POST) (must <= MAX_BODY_SIZE, see Config file)
- a validity status

note: no explicit information about CGI, which is handled afterwards at the application level (the Request is a protocol-level data structure)

## Implementation
See Request.hpp and RequestParser.hpp

How the main loop will handle this:
```cpp
   while (1)
    {
        std::map<int, RequestParser> request_parsers;
        Request *req = new Request();

        // ...

        poll(pfds);
        ssize_t ret = read(sockFd, buf, READ_BUF_SIZE);
        if (read <= 0)
            return handle_cases...
        else
        {
            request_parsers[sockFd].feed(buf, req); // call the parser on the buffer to fill the
   Request

            switch (request_parsers[sockFd].getState()) { // check if a Request could be parsed
   from the buffer,
                                          // or if more bytes need to be read
                case REQ_PARSE_PARTIAL:
                    continue;
                case REQ_PARSE_COMPLETE:
                    handle_request(req);
                case REQ_PARSE_ERROR:
                    req_par.clear(req); // clear the parser and the Request
                    return REQ_PARSE_ERR;
        }
    }
```

n.b. (Claude):
> Why socketFd as parameter in handlers?
Because each handler needs to send an HTTP response back to the client.
> When you call handle_parse_error(socketFd, 400), that function must:
> - Format an HTTP 400 response
> - Call send(socketFd, ...) to transmit it back to the client
> The socketFd is your communication channel with the client. Without it, you can't reply.
> First principle: The socket is a bidirectional pipe. You read the request from it (in parser), then write the response to it (in handlers). Same file descriptor, opposite direction.

### Methods
- GET:
	- no body. If body OR header Content-Length, undefined => reject the request with a 4xx client error response ([Mozilla - GET](https://developer.mozilla.org/en-US/docs/Glossary/Cacheable)). => we choose: 400: Bad Request

- DELETE:
	- Body ? => Ignore or error

[HTTP/1.1](https://www.w3.org/Protocols/rfc2616/rfc2616-sec9.html#sec9.7):
> The DELETE method requests that the origin server delete the resource identified by the Request-URI. This method MAY be overridden by human intervention (or other means) on the origin server. The client cannot be guaranteed that the operation has been carried out, even if the status code returned from the origin server indicates that the action has been completed successfully. However, the server SHOULD NOT indicate success unless, at the time the response is given, it intends to delete the resource or move it to an inaccessible location.

> A successful response SHOULD be 200 (OK) if the response includes an entity describing the status, 202 (Accepted) if the action has not yet been enacted, or 204 (No Content) if the action has been enacted but the response does not include an entity.

### Headers
#### Required headers:
- `Content-length` for POST requests. cf. HTTP/1.0:
> A valid Content-Length is required on all HTTP/1.0 POST requests. An HTTP/1.0 server should respond with a 400 (bad request) message if it cannot determine the length of the request message's content.<br>
- `Content-Type` for POST requests. cf. HTTP/1.0:
> The POST HTTP method sends data to the server. The type of the body of the request is indicated by the header.
- `Host`. cf. Claude:
> Even though HTTP/1.0 doesn't strictly require it, browsers send it and you'll need it for routing

#### Implementation
- store everything as a string, then validate each header
- duplicate headers: possible, but only for if the entire field-value for that header field is defined as a comma-separated list. See
[HTTP RFC2616](https://www.w3.org/Protocols/rfc2616/rfc2616-sec4.html#sec4.2):
	> Multiple message-header fields with the same field-name MAY be present in a message if and only if the entire field-value for that header field is defined as a comma-separated list [i.e., #(values)]. It MUST be possible to combine the multiple header fields into one "field-name: field-value" pair, without changing the semantics of the message, by appending each subsequent field-value to the first, each separated by a comma. The order in which header fields with the same field-name are received is therefore significant to the interpretation of the combined field value, and thus a proxy MUST NOT change the order of these field values when a message is forwarded

## HTTP request structure (HTTP/1.1 - RFC 9112)
# Parsing in the [HTTP/1.1 specification (RFC 9112)](https://www.rfc-editor.org/rfc/rfc9112.html)

## 2. Message
> HTTP/1.1 clients and servers communicate by sending messages. See Section 3 of [HTTP] for the general terminology and core concepts of HTTP.

### 2.1. Message Format
> An HTTP/1.1 message consists of a start-line followed by a CRLF and a sequence of octets in a format similar to the Internet Message Format [RFC5322]: zero or more header field lines (collectively referred to as the "headers" or the "header section"), an empty line indicating the end of the header section, and an optional message body.

```
  HTTP-message   = start-line CRLF
                   *( field-line CRLF )
                   CRLF
                   [ message-body ]
```

> A message can be either a request from client to server or a response from server to client. Syntactically, the two types of messages differ only in the start-line, which is either a request-line (for requests) or a status-line (for responses), and in the algorithm for determining the length of the message body (Section 6).

```
  start-line     = request-line / status-line
```

#### Implementation
**=> 8192 Bytes read + 8016 bytes limit on line size for request-line and headers (n.b.: 8000 bytes for URI + 16 Bytes for `DELETE  HTTP/1.1`)**


### 2.2. Message Parsing
#### General parsing procedure
> The normal procedure for parsing an HTTP message is to read the start-line into a structure, read each header field line into a hash table by field name until the empty line, and then use the parsed data to determine if a message body is expected. If a message body has been indicated, then it is read as a stream until an amount of octets equal to the message body length is read or the connection is closed.
##### Implementation
**=>Read the request-line into our class Request (we have the fields for it)**

**=>Read each header field line into a `map<pair<string, string>>`.** N.b.: lowercase everything before storing it in the map, and if we have duplicate headers, add their content by order of appearance, separated by a `,` (see other file)

**=>check if the `content-length` or `transfer-encoding` header is present**


> A recipient MUST parse an HTTP message as a sequence of octets in an encoding that is a superset of US-ASCII [USASCII]. Parsing an HTTP message as a stream of Unicode characters, without regard for the specific encoding, creates security vulnerabilities due to the varying ways that string processing libraries handle invalid multibyte character sequences that contain the octet LF (%x0A). String-based parsers can only be safely used within protocol elements after the element has been extracted from the message, such as within a header field line value after message parsing has delineated the individual field lines.

> Although the line terminator for the start-line and fields is the sequence CRLF, a recipient MAY recognize a single LF as a line terminator and ignore any preceding CR.

> A sender MUST NOT generate a bare CR (a CR character not immediately followed by LF) within any protocol elements other than the content. A recipient of such a bare CR MUST consider that element to be invalid or replace each bare CR with SP before processing the element or forwarding the message.

> Older HTTP/1.0 user agent implementations might send an extra CRLF after a POST request as a workaround for some early server applications that failed to read message body content that was not terminated by a line-ending. An HTTP/1.1 user agent MUST NOT preface or follow a request with an extra CRLF. If terminating the request message body with a line-ending is desired, then the user agent MUST count the terminating CRLF octets as part of the message body length.

#### Whitespace between start-line and first header field
> A sender MUST NOT send whitespace between the start-line and the first header field.
> A recipient that receives whitespace between the start-line and the first header field MUST either:
- reject the message as invalid or
- consume each whitespace-preceded line without further processing of it (i.e., ignore the entire line, along with any subsequent lines preceded by whitespace, until a properly formed header field is received or the header section is terminated).<br>
(Reason: security)
##### Implementation
IF there is whitespace between the start-line/request-line and the first header field:<br>
**=> reject the request as invalid (400 Bad request)**


#### [3.2.4. Field Parsing (RFC 7230)](https://www.rfc-editor.org/rfc/rfc7230#section-3.2.4)
> No whitespace is allowed between the header field-name and colon. In the past, differences in the handling of such whitespace have led to security vulnerabilities in request routing and response handling. A server MUST reject any received request message that contains whitespace between a header field-name and colon with a response code of 400 (Bad Request). A proxy MUST remove any such whitespace from a response message before forwarding the message downstream.
##### Implementation
IF there is whitespace before the colon in a header<br>
**=> reject the request as invalid (400 Bad request)**

#### [3.2.5. Field Limits (RFC 7230)](https://www.rfc-editor.org/rfc/rfc7230#section-3.2.5)
> HTTP does not place a predefined limit on the length of each header field or on the length of the header section as a whole, as described in Section 2.5.  Various ad hoc limitations on individual header field length are found in practice, often depending on the specific field semantics.
##### Implementation
IF a header field is longer than 4000 characters (NGINX: 4-8K)<br>
**=> reject the request as invalid (413 Content too large)**

#### An HTTP Request doesn't match the grammar
> When a server listening only for HTTP request messages, or processing what appears from the start-line to be an HTTP request message, receives a sequence of octets that does not match the HTTP-message grammar aside from the robustness exceptions listed above, the server SHOULD respond with a 400 (Bad Request) response and close the connection.<br>
Robustness:
> In the interest of robustness, a server that is expecting to receive and parse a request-line SHOULD ignore at least one empty line (CRLF) received prior to the request-line.

##### Implementation
IF a request has bad HTTP grammar:<br>
**=> respond with 400 (Bad Request)**<br>
**=> close the connection**

## 3. Request Line
> A request-line begins with a method token, followed by a single space (SP), the request-target, and another single space (SP), and ends with the protocol version.

```
  request-line   = method SP request-target SP HTTP-version
```

### Implementation
**=> split line in three. if more than three elements, 400 bad request**

> HTTP does not place a predefined limit on the length of a request-line, as described in Section 2.3 of [HTTP]. A server that receives a method longer than any that it implements SHOULD respond with a 501 (Not Implemented) status code. A server that receives a request-target longer than any URI it wishes to parse MUST respond with a 414 (URI Too Long) status code (see Section 15.5.15 of [HTTP]). Various ad hoc limitations on request-line length are found in practice. It is RECOMMENDED that all HTTP senders and recipients support, at a minimum, request-line lengths of 8000 octets.

### Implementation
**=> if method doesn't match GET, POST or DELETE => 501 NOT_IMPLEMENTED**

#### Max header/request line size
> Various ad hoc limitations on request-line length are found in practice. It is RECOMMENDED that all HTTP senders and recipients support, at a minimum, request-line lengths of 8000 octets.

- [StackOverflow](https://stackoverflow.com/questions/69537409/what-is-maximum-length-of-each-line-in-each-http-request-and-headers-that-can-co)

### 3.1. Method
> The method token indicates the request method to be performed on the target resource. The request method is case-sensitive.

```
  method         = token
```

### Implementation
**=> parse method in a case-sensitive way**


# Body parsing
### 2.2. Message Parsing
#### General parsing procedure
> The normal procedure for parsing an HTTP message is to read the start-line into a structure, read each header field line into a hash table by field name until the empty line, and then use the parsed data to determine if a message body is expected. If a message body has been indicated, then it is read as a stream until an amount of octets equal to the message body length is read or the connection is closed.
##### Implementation
**=>check if the `content-length` or `transfer-encoding` header is present (see below for details on handling)**<br>
**=>check if content-length < MAX_BODY_SIZE (set it to 10Mb [like said here](https://stackoverflow.com/questions/2364840/what-is-the-size-limit-of-an-http-post-request))**
**=> read until:**
  **- if chunked, until end marker is reached**
  **- if content-length, until size_t bodyRead == bodySize**
  **- if connection is closed before either of these conditions is reached => 400 Bad request**
  **(n.b.: in Server loop, use REQ_PARSE_PARTIAL to continue reading)**

## RFC 7230 – (HTTP/1.1): Message Syntax and Routing
## [3.  Message Format](https://www.rfc-editor.org/rfc/rfc7230#section-3)
### [3.2.  Header Fields](https://www.rfc-editor.org/rfc/rfc7230#section-3.2)
### [3.3.  Message Body](https://www.rfc-editor.org/rfc/rfc7230#section-3.3)
#### [3.3.1.  Transfer-Encoding](https://www.rfc-editor.org/rfc/rfc7230#section-3.3.1)
> A recipient MUST be able to parse the chunked transfer coding ([Section 4.1](https://www.rfc-editor.org/rfc/rfc7230#section-4.1)) because it plays a crucial role in framing messages when the payload body size is not known in advance.
> A server that receives a request message with a transfer coding it does not understand SHOULD respond with 501 (Not Implemented).
##### Implementation
**=>parse transfer-encoding: chunked**<br>
**=>Other encodings: respond with 501 not implemented (DONE)**

#### [3.3.2. Content-length header](https://www.rfc-editor.org/rfc/rfc7230#section-3.3.2)
> When a message does not have a Transfer-Encoding header field, a Content-Length header field can provide the anticipated size, as a decimal number of octets, for a potential payload body.
> A user agent SHOULD send a Content-Length in a request message when no Transfer-Encoding is sent and the request method defines a meaning for an enclosed payload body.  For example, a Content-Length header field is normally sent in a POST request even when the value is 0 (indicating an empty payload body).  A user agent SHOULD NOT send a Content-Length header field when the request message does not contain a payload body and the method semantics do not anticipate such a body.

> If a message is received that has multiple Content-Length header fields with field-values consisting of the same decimal value, or a single Content-Length header field with a field value containing a list of identical decimal values (e.g., "Content-Length: 42, 42"), indicating that duplicate Content-Length header fields have been generated or combined by an upstream message processor, then the recipient MUST either reject the message as invalid or replace the duplicated field-values with a single valid Content-Length field containing that decimal value prior to determining the message body length or forwarding the message.

[RFC 9112 Section 8](https://www.rfc-editor.org/rfc/rfc9112.html#name-handling-incomplete-message):<br>
> A message that uses a valid Content-Length is incomplete if the size of the message body received (in octets) is less than the value given by Content-Length.


##### Implementation
**=>content-length must have a decimal value (only digits, no . or ,) (DONE)**<br>
```cpp
sstream strm;
input >> strm;
if !isdigit(strm.last_char)
  break;
```
**=>if method == GET or DELETE && hasHeader(content-length) => 400 Bad request (DONE)**
**=>handle POST requests with content-length:**<br>
**=>if content-length has ',' => 400 Bad request (DONE)**
**- if content-length == 0 => handle the request (DONE)**
**- if content-length > MAX_BODY_SIZE=> 400 Bad request (DONE)**
**- if content-length > body && read returns 0 =>400 Bad request and close connection**


#### [3.3.3.  Message Body Length - RFC 7230](https://www.rfc-editor.org/rfc/rfc7230#section-3.3.3)
> The length of a message body is determined by one of the following (in order of precedence):

> 1.  Any response to a HEAD request and any response with a 1xx (Informational), 204 (No Content), or 304 (Not Modified) status code is always terminated by the first empty line after the header fields, regardless of the header fields present in the message, and thus cannot contain a message body.

##### Implementation
**=>if response has 204 (No Content) status code => no body**

> 3. If a Transfer-Encoding header field is present in a request and the chunked transfer coding is not the final encoding, the message body length cannot be determined reliably; the server MUST respond with the 400 (Bad Request) status code and then close the connection.

##### Implementation
**=>if transfer-encoding's value is not exactly "chunked", =>400 Bad request and close the connection (DONE, see above)**<br>

> (3. continued) If a message is received with both a Transfer-Encoding and a Content-Length header field, the Transfer-Encoding overrides the Content-Length.  Such a message might indicate an attempt to perform request smuggling (Section 9.5) or response splitting (Section 9.4) and ought to be handled as an error.  A sender MUST remove the received Content-Length field prior to forwarding such a message downstream.

##### Implementation
**=>  if a request has both Transfer-Encoding and Content-Length headers => 400 bad request (DONE)**

> 4.  If a message is received without Transfer-Encoding and with either multiple Content-Length header fields having differing field-values or a single Content-Length header field having an invalid value, then the message framing is invalid and the recipient MUST treat it as an unrecoverable error.  If this is a request message, the server MUST respond with a 400 (Bad Request) status code and then close the connection.  If this is a response message received by a proxy, the proxy MUST close the connection to the server, discard the received response, and send a 502 (Bad Gateway) response to the client.  If this is a response message received by a user agent, the user agent MUST close the connection to the server and discard the received response.

##### Implementation
**=> if request with content-length containing invalid value => 400 Bad Request and close the connection (see above) (DONE)**

> 5.  If a valid Content-Length header field is present without Transfer-Encoding, its decimal value defines the expected message body length in octets.  If the sender closes the connection or the recipient times out before the indicated number of octets are received, the recipient MUST consider the message to be incomplete and close the connection.

##### Implementation
**=> implement this after checking if it needs any addition to the code or if handled already by REQ_PARSE_PARTIAL**

> A server MAY reject a request that contains a message body but not a Content-Length by responding with 411 (Length Required).

##### Implementation
**=> undecided whether and how to implement this**<br>
**=> we already handle printf 'GET / HTTP/1.1\r\nHost:example.com\r\nblablablabla: hello\r\n\r\nBodyBodyBodyBody' | nc localhost 8080`: it gives
HTTP/1.1 200 OK<br>
HTTP/1.1 400 Bad Request<br> => could not find \r\n\r\n for second request. read returns 0 => bad request, all good**

### > 3.4.  Handling Incomplete Messages<br>
> A server that receives an incomplete request message, usually due to a canceled request or a triggered timeout exception, MAY send an error response prior to closing the connection

> A message body that uses the chunked transfer coding is incomplete if the zero-sized chunk that terminates the encoding has not been received.  A message that uses a valid Content-Length is incomplete if the size of the message body received (in octets) is less than the value given by Content-Length.  A response that has neither chunked transfer coding nor Content-Length is terminated by closure of the connection and, thus, is considered complete regardless of the number of message body octets received, provided that the header section was received intact.

#### Implementation
**=> not sure whether we need to implement this**

## [4.  Transfer Codings](https://www.rfc-editor.org/rfc/rfc7230#section-4)
> All transfer-coding names are case-insensitive.
### Implementation
**=> lowercase header field if header name is "transfer-encoding" (DONE)**

### [4.1.  Chunked Transfer Coding](https://www.rfc-editor.org/rfc/rfc7230#section-4.1)
> The chunked transfer coding wraps the payload body in order to transfer it as a series of chunks, each with its own size indicator, followed by an OPTIONAL trailer containing header fields.  Chunked enables content streams of unknown size to be transferred as a sequence of length-delimited buffers, which enables the sender to retain connection persistence and the recipient to know when it has received the entire message.

#### Implementation
**=> keep connection open until everything received or close after a certain number of bytes received?**

```BNF
chunked-body   = *chunk
                      last-chunk
                      trailer-part
                      CRLF

     chunk          = chunk-size [ chunk-ext ] CRLF
                      chunk-data CRLF
     chunk-size     = 1*HEXDIG
     last-chunk     = 1*("0") [ chunk-ext ] CRLF

     chunk-data     = 1*OCTET ; a sequence of chunk-size octets
```

> The chunk-size field is a string of hex digits indicating the size of the chunk-data in octets.  The chunked transfer coding is complete when a chunk with a chunk-size of zero is received, possibly followed by a trailer, and finally terminated by an empty line. 
> A recipient MUST be able to parse and decode the chunked transfer coding
> A recipient MUST ignore unrecognized chunk extensions. A server ought to limit the total length of chunk extensions received in a request to an amount reasonable for the services provided, in the same way that it applies length limitations and timeouts for other parts of a message, and generate an appropriate 4xx (Client Error) response if that amount is exceeded.

[RFC 9112 Section 8](https://www.rfc-editor.org/rfc/rfc9112.html#name-handling-incomplete-message):<br>
> A message body that uses the chunked transfer coding is incomplete if the zero-sized chunk that terminates the encoding has not been received.

#### Implementation
**=> don't implement trailer-part**<br>
**=> ignore chunk extensions or reject them as 400 Bad request ?**<br>
**=> get chunk line by finding CRLF: convert chunk size to int using hex to int (needed ?)**<br>
**=> get chunk line by finding CRLF: **<br>
**=> if chunk-length == 0, find another CRLF (so we have 0CRLFCRLF) and exit the loop. Otherwise, if ending CRLF not found => 400 Bad request**<br>


**=> chunking handling pseudocode (from RFC 9112):**
```
  length := 0
  read chunk-size, chunk-ext (if any), and CRLF
  while (chunk-size > 0) {
     read chunk-data and CRLF
     append chunk-data to content
     length := length + chunk-size
     read chunk-size, chunk-ext (if any), and CRLF
  }
  read trailer field
  while (trailer field is not empty) {
     if (trailer fields are stored/forwarded separately) {
         append trailer field to existing trailer fields
     }
     else if (trailer field is understood and defined as mergeable) {
         merge trailer field with existing header fields
     }
     else {
         discard trailer field
     }
     read trailer field
  }
  Content-Length := length
  Remove "chunked" from Transfer-Encoding
```
