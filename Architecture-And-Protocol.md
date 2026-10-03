## Architecture and Protocol

### Overview

ArgusTransfer provides HTTP-like inter-process communication (IPC) over Windows named pipes. Instead of running a full HTTP server, services expose a REST-like API through a lightweight text-based protocol called **ARGUS/1.0**.

The request flow through the system is:

```
Client (ArgusClient)
   |
   |  NamedPipeClientStream
   v
Server (ArgusPipeHostBackgroundService)
   |
   |  ArgusRequestSerializer.ReadAsync
   v
Router (ArgusRouter)
   |
   v
Global Middleware Pipeline
   (exception handler -> authentication -> module middleware)
   |
   v
Per-Endpoint Middleware
   |
   v
Endpoint Handler (ArgusHandlerDelegate)
   |
   |  Sets context.Response
   v
ArgusResponseSerializer.WriteAsync
   |
   |  NamedPipeServerStream
   v
Client receives ArgusResponse
```

### The ARGUS/1.0 Wire Protocol

ARGUS/1.0 is a request/response protocol modeled after HTTP/1.1. The request or status line and the headers are UTF-8 text; the body is transmitted as raw bytes whose length (`Content-Length` or chunk sizes) is counted in bytes, so text in any language and binary payloads round-trip exactly. Bodies can optionally be compressed (see [[Compression]]).

#### Request Format

```
{VERB} {ROUTE} ARGUS/1.0\r\n
{Header-Name}: {Header-Value}\r\n
...\r\n
\r\n
{Body}
```

#### Response Format

```
ARGUS/1.0 {StatusCode} {ReasonPhrase}\r\n
{Header-Name}: {Header-Value}\r\n
...\r\n
\r\n
{Body}
```

### Verbs, Status Codes, and Headers

The full enumerations -- six verbs, thirteen status codes with their canonical reason phrases, and the standard header names -- live in [[Wire Format Reference|Wire-Format-Reference]]. That page is the authoritative reference and stays in sync with `ArgusTransfer/Protocol/`.

### Message Model

All messages inherit from the abstract `ArgusMessage` base class:

```
ArgusMessage (abstract)
├── CorrelationToken : Guid
├── Timestamp : DateTime
├── Headers : Dictionary<string, string>
├── Body : string
├── BodyStream : Stream
└── IsStreamed : bool

ArgusRequest : ArgusMessage
├── Verb : ArgusVerb
├── Route : string
├── QueryParameters : Dictionary<string, string>
├── Accept : string
├── Authorization : string
├── AuthorizationScheme : string        (read-only, parsed)
└── AuthorizationParameter : string     (read-only, parsed)

ArgusResponse : ArgusMessage
└── StatusCode : ArgusStatusCode
```

A message carries its payload either as a `Body` string or a `BodyStream` for chunked transfer encoding. When `BodyStream` is set, `IsStreamed` returns `true`.

### Correlation Tokens

Every `ArgusRequest` is created with a unique `CorrelationToken` (a `Guid`). After the handler produces a response, the router automatically stamps the same `CorrelationToken` on the `ArgusResponse`. This allows clients to correlate responses to their originating requests.

### Example Wire Exchange

**Request:**

```
POST /sampleitems ARGUS/1.0
X-Correlation-Token: a1b2c3d4-e5f6-7890-abcd-ef1234567890
X-Timestamp: 2026-03-28T10:30:00.0000000Z
Content-Type: text/plain
Content-Length: 42

{"name":"Widget","description":"A widget"}
```

**Response:**

```
ARGUS/1.0 201 Created
X-Correlation-Token: a1b2c3d4-e5f6-7890-abcd-ef1234567890
X-Timestamp: 2026-03-28T10:30:00.1234567Z
Content-Type: text/plain
Content-Length: 89

{"id":"f7e6d5c4-b3a2-1098-7654-321fedcba098","name":"Widget","description":"A widget"}
```
