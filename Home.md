# Webserv Wiki

Welcome to the Webserv project wiki. 

This page outlines the core requirements, architecture, and coding standards for our Nginx-like HTTP server.

## 1. Project Overview

Webserv is a high-performance, non-blocking HTTP/1.1 server implemented in C++98. It uses an event-driven architecture based on `epoll` to handle multiple concurrent connections efficiently.

### Core Features
- **Static File Service**: Serving HTML, CSS, JS, images, etc.
- **CGI Support**: Executing scripts (e.g., Python, PHP) via the Common Gateway Interface.
- **File Upload**: Support for `multipart/form-data` and binary uploads.
- **Custom Error Pages**: Configurable error pages for various HTTP status codes.
- **Redirection**: Support for 301/302 HTTP redirections.
- **Directory Listing**: Automatic generation of directory indexes.

## 2. Technical Requirements

- **Language**: C++98 (Strict adherence, no C++11+ features).
- **I/O Model**: `epoll` (Linux-specific) for non-blocking I/O.
- **Protocol**: HTTP/1.1 (RFC 7230, RFC 7231).
- **Configuration**: Nginx-like configuration file format.
- **Concurrency**: Event-driven, single-threaded (or multi-threaded if specified) handling of multiple ports and clients.

## 3. System Architecture

Our architecture follows a strict layered approach to ensure maintainability and separation of concerns.

### Layered Architecture

```mermaid
graph TD
    A[Client Browser] <-->|TCP/HTTP| B[Server Core]
    
    subgraph "I/O Layer (epoll)"
        B <--> C[Client Manager]
    end

    subgraph "Protocol Layer"
        C --> D[Request Parser]
        E[Response Builder] --> C
    end

    subgraph "Routing & Logic"
        D --> F{Router}
        F -->|Static| G[File Handler]
        F -->|Dynamic| H[CGI Handler]
        F -->|Upload| I[Upload Handler]
        F -->|Error| J[Error Handler]
        G & H & I & J--> E
    end
```

### Request Lifecycle

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server (epoll)
    participant P as Parser
    participant R as Router
    participant H as Handler

    C->>S: TCP Connection / Data
    S->>P: Raw Buffer
    P->>P: State Machine Parsing
    P->>R: HttpRequest Object
    R->>H: Route to Location
    H->>S: HttpResponse Object
    S->>C: Send Data (Non-blocking)
```

## 4. Configuration Specification

The server is configured via a `.conf` file with the following structure:

### Main Context: `server`
| Directive | Purpose | Default |
| :--- | :--- | :--- |
| `listen` | Port to bind to | **Required** |
| `host` | Interface IP | `0.0.0.0` |
| `server_name` | Virtual host names | `""` |
| `error_page` | Custom error page mapping (e.g., `error 404 /404.html`) | `""`
| `client_max_body_size` | Max upload size | `1M` |

### Location Context: `location`
| Directive | Description | Example |
| :--- | :--- | :--- |
| `allow_methods` | Permitted HTTP methods | `GET POST DELETE` |
| `root` | Root directory for files | `/var/www/html` |
| `index` | Default index file | `index.html` |
| `autoindex` | Directory listing toggle | `on` / `off` |
| `return` | HTTP Redirection | `301 /new-url` |
| `cgi_path` | Path to CGI interpreter | `/usr/bin/python3` |
| `upload_path` | Directory for uploads | `/tmp/uploads` |


## 5. Coding Standards

### Naming Conventions
| Entity | Format | Example |
| :--- | :--- | :--- |
| **Classes** | `UpperCamelCase` | `ConfigParser` |
| **Functions** | `lowerCamelCase` | `handleRequest()` |
| **Variables** | `snake_case` | `request_buffer` |
| **Private Members** | `_prefix` | `_epoll_fd` |
| **Constants** | `UPPER_SNAKE` | `MAX_EVENTS` |

### Code Structure Rules
| Rule | Description |
| :--- | :--- |
| **Namespace** | All code must be inside `namespace wsv`. |
| **Header Guards** | Use `#ifndef MODULE_NAME_HPP`. |
| **Memory** | RAII principles; avoid manual `new`/`delete`. |

## 6. Error Handling
| Phase | Strategy | Action |
| :--- | :--- | :--- |
| **Configuration** | Fail-fast | Throw exception, terminate program. |
| **Runtime** | Resilient | Catch exception, return 4xx/5xx response. |
| **Logging** | Structured | Use `Logger` (INFO, WARNING, ERROR, DEBUG). |

