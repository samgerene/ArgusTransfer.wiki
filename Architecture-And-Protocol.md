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

ARGUS/1.0 is a text-based request/response protocol modeled after HTTP/1.1. Messages are transmitted over named pipes as UTF-8 text.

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

### Verbs

The `ArgusVerb` enum defines the supported request verbs:

| Verb | Description |
|------|-------------|
| `GET` | Retrieve a resource |
| `POST` | Create a new resource |
| `PUT` | Replace an existing resource |
| `PATCH` | Partially update an existing resource |
| `HEAD` | Retrieve headers only (no body in response) |
| `DELETE` | Remove a resource |

### Status Codes

The `ArgusStatusCode` enum defines the supported response status codes:

| Code | Name | Description |
|------|------|-------------|
| 200 | Ok | The request succeeded |
| 201 | Created | A new resource was created |
| 204 | NoContent | The request succeeded with no response body |
| 400 | BadRequest | The request was malformed or invalid |
| 401 | Unauthorized | Authentication is required |
| 403 | Forbidden | The request is not allowed |
| 404 | NotFound | The requested resource or route was not found |
| 406 | NotAcceptable | The server cannot produce a response matching the Accept header |
| 409 | Conflict | The request conflicts with the current state of the resource |
| 422 | UnprocessableEntity | The request body is syntactically correct but semantically invalid |
| 500 | InternalServerError | An unexpected error occurred on the server |
| 501 | NotImplemented | The route exists but the verb is not supported |
| 503 | ServiceUnavailable | The server is temporarily unable to handle the request |

### Standard Headers

The `ArgusHeaderNames` class defines the standard headers:

| Header | Description |
|--------|-------------|
| `X-Correlation-Token` | A GUID that uniquely identifies a request/response exchange |
| `X-Timestamp` | ISO 8601 timestamp of when the message was created |
| `Content-Type` | The MIME type of the message body |
| `Content-Length` | The size of the body in bytes |
| `Accept` | The preferred response content type |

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
└── Accept : string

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
