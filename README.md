# Webserv

An HTTP/1.1 web server written from scratch in C++98, configured with an NGINX-style config file.

![42 Lausanne](https://img.shields.io/badge/42-Lausanne-black?style=flat) ![C++98](https://img.shields.io/badge/C%2B%2B-98-blue?style=flat) ![Linux](https://img.shields.io/badge/platform-Linux-lightgrey?style=flat)

Team project with [@Nesplee](https://github.com/Nesplee).

## Overview

The goal was to write a working HTTP server without any networking library: raw sockets, one non-blocking event loop, and only the C++98 standard library. The server reads a config file, listens on several ports at once, serves static sites, accepts uploads, deletes files and runs CGI scripts. Every client socket read and write goes through a single `select()` call. CGI is the exception: it runs synchronously with its own 5-second timeout, so a slow script pauses the server (a known limitation).

## Features

- Multiple virtual servers, each with its own `listen` address, `root`, body size limit and error pages
- Name-based virtual hosting: servers sharing a port are selected by the `Host` header
- `GET`, `POST` and `DELETE`, restricted per route with `allowed_methods`
- Static files with MIME type detection (HTML, CSS, JS, images, PDF, audio/video, ...)
- Index files and optional directory listing (`autoindex`)
- File uploads to a configured `upload_store`
- HTTP redirects (`301`) per route
- `Transfer-Encoding: chunked` request bodies
- CGI by file extension (e.g. `.py` -> `/usr/bin/python3`), with a 5-second timeout
- Custom error pages for 400, 404, 405, 413 and 500
- Config errors reported with their line number; clean shutdown on `SIGINT` / `SIGTERM`

## How it works

### Request lifecycle

```
recv() -> client buffer -> request complete? -> HTTPParser -> RequestHandler -> ResponseBuilder
       -> HTTPSerializer -> response buffer -> send() (when select() says writable) -> close
```

### Event loop (`src/server.cpp`)

`server::run()` rebuilds two `fd_set`s on every iteration:

- listening sockets go in the read set;
- a client socket goes in the **write** set if it has a pending response, otherwise in the **read** set.

After `select()` returns, new connections are accepted and set to `O_NONBLOCK`. Readable clients append up to 8 KB to their request buffer. Once the buffer holds a complete request (headers ended by `\r\n\r\n`, plus a body that matches `Content-Length` or ends with the `0\r\n\r\n` chunk terminator), it is passed to `HTTPServerEngine::processRequest()`. The result is stored in the client's response buffer and sent in pieces as the socket becomes writable. Partial `send()` calls are handled by keeping the unsent rest. The connection is closed once the response is fully sent (`Connection: close`, no keep-alive).

`SIGPIPE` is ignored so a client that disconnects mid-response does not kill the server.

### Sockets (`ASocket`, `SocketServer`, `SocketClient`)

`ASocket` is an abstract base that owns the file descriptor and closes it in its destructor. `SocketServer` wraps `socket()`, `SO_REUSEADDR`, `fcntl(O_NONBLOCK)`, `bind()`, `listen()` and `accept()`. `SocketClient` holds the per-connection request and response buffers. If two `server` blocks use the same port, only one listening socket is opened.

### Config parsing (`src/Config.cpp`)

`ConfigParser` is a small hand-written tokenizer and recursive parser. It reads `server { ... }` blocks containing `location { ... }` blocks, skips `#` comments and tracks line numbers. Each directive is validated (IPv4 address and port range for `listen`, `on`/`off` for booleans, missing `;`, unknown directives) and errors are thrown as `ConfigParserE` with a message like `Line 12: Unknown server directive: foo`. The result is a `std::vector<ServerConfig>`, each holding a list of `LocationConfig`.

Supported directives:

| Scope | Directives |
|---|---|
| `server` | `listen`, `server_name`, `max_body_size`, `root`, `error_page` |
| `location` | `allowed_methods`, `root`, `index`, `autoindex`, `redirect_url`, `allow_upload`, `upload_store`, `cgi_extension` |

### Parsing and routing

- `HTTPParser` splits the request line, validates the method and HTTP version, lowercases header names and decodes chunked bodies. Malformed input throws `RequestE`, which becomes a `400 Bad Request`.
- `RequestHandler` picks the `ServerConfig` from the port and `Host` header, then the `LocationConfig` by **longest prefix match** on the URI. It then checks redirects, allowed methods (`405`), and body size (`413`) before dispatching to `_handleGET`, `_handlePOST` or `_handleDELETE`.
- File paths are built alias-style: the location prefix is replaced by the location `root`. Paths containing `/../` are rejected with `403`.
- `ResponseBuilder` builds success and error responses and loads the custom error page when one is configured.

### CGI (`src/CGIHandler.cpp`)

When the requested file's extension matches a `cgi_extension`, the server:

1. builds a CGI/1.1 environment (`REQUEST_METHOD`, `QUERY_STRING`, `CONTENT_LENGTH`, `CONTENT_TYPE`, `PATH_INFO`, `SERVER_*`, and every request header as `HTTP_*`);
2. creates two pipes and `fork()`s; the child redirects stdin/stdout, `chdir()`s to the script's directory and `execve()`s the interpreter;
3. the parent writes the request body to the child's stdin and reads its stdout, both through `select()` with a 5-second timeout. A script that hangs is killed with `SIGKILL`;
4. `Status:` and `Content-Type:` headers from the script output are applied to the HTTP response. A failed or timed-out script returns `502 Bad Gateway`.

### Status codes used

`200`, `201` (upload), `204` (delete), `301` (redirect), `400`, `403`, `404`, `405`, `413`, `500`, `502`.

## Build & run

Requirements: a C++ compiler, `make`, Linux. Python 3 for the CGI example and tests.

```bash
make
./webserv config/server.conf
```

The sample config starts three servers:

| Port | `server_name` | Purpose |
|---|---|---|
| 8080 | `localhost` | Static site (`www/server1`) |
| 8081 | `api.localhost` | CGI, uploads, delete (`www/server2`) |
| 8082 | `test.localhost` | Static site and a redirect (`www/server3`) |

Example requests:

```bash
# Static page
curl -i http://127.0.0.1:8080/

# CGI with a query string, then with a POST body
curl -i "http://127.0.0.1:8081/scripts/hello.py?name=42"
curl -i -X POST -d "hello" http://127.0.0.1:8081/scripts/hello.py

# Upload a file (stored as www/server2/uploads/note.txt)
curl -i -X POST --data-binary @README.md http://127.0.0.1:8081/upload/note.txt

# Chunked upload
curl -i -X POST -H "Transfer-Encoding: chunked" --data-binary @README.md \
     http://127.0.0.1:8081/upload/chunked.txt

# Delete a file in www/server2/files (204, or 404 if it does not exist)
echo test > www/server2/files/old.txt
curl -i -X DELETE http://127.0.0.1:8081/files/old.txt

# Redirect: 301 to /new
curl -i http://127.0.0.1:8082/old

# Method not allowed: 405
curl -i -X DELETE http://127.0.0.1:8080/
```

### Tests

The `tests/` folder holds two Python scripts that talk to the server over raw sockets. Start the server first, then:

```bash
python3 tests/test_webserv.py --verbose     # static files, methods, CGI, chunked, limits,
                                            # slow and concurrent clients, invalid requests
python3 tests/eval_correction.py --verbose  # follows the sections of the 42 evaluation sheet
```

## Project structure

```
.
├── webserv.cpp          # entry point: parse config, start server
├── inc/                 # headers
├── src/
│   ├── server.cpp       # select() event loop
│   ├── ASocket.cpp      # socket base class
│   ├── SocketServer.cpp / SocketClient.cpp
│   ├── Config.cpp       # config file parser
│   ├── HTTPParser.cpp / HTTPSerializer.cpp
│   ├── RequestHandler.cpp / ResponseBuilder.cpp
│   ├── CGIHandler.cpp   # fork/execve/pipe CGI runner
│   └── FileHandler.cpp  # file I/O, directory listing, path checks
├── config/server.conf   # sample config with 3 servers
├── www/                 # sample sites, error pages, CGI script
└── tests/               # Python test scripts
```

## What I learned

- How a single-threaded server stays responsive: non-blocking sockets, one `select()` for reads and writes, and per-client buffers for partial reads and partial sends.
- HTTP is mostly about edge cases: knowing when a request is complete, chunked decoding, header case-insensitivity, and choosing the right status code.
- Running CGI safely: pipes, `fork`/`execve`, building the environment, and killing scripts that never finish.
- Writing a config parser with useful error messages, and splitting the code so parsing, routing and response building can be changed independently.
