# Metriquee SDK specification

Every language gets its own Metriquee SDK. All of them follow this document and pass the same
[test fixtures](fixtures), so an app looks the same in the dashboard whatever it is written in.
[Metriquee.NetCore](https://github.com/metriquee/metriquee-netcore) is the first implementation, and
the rules here come from it and from the ingest API.

An SDK sends over two channels:

| Channel | What goes there | Format |
|---|---|---|
| `POST <ingest>/api/logs` | requests, errors, metrics, health, logs | JSON batch, gzip |
| `POST <ingest>/v1/traces` | traces | OTLP/HTTP, protobuf |

"Must" means the same behaviour in every SDK. Elsewhere the result is the same and the API follows the
habits of the language.

## Connection

The app gives one connection string: `scheme://<key>@host[:port][/path]`. The key is URL-decoded and sent
in the `X-Api-Key` header of every request. The ingest address is the scheme, host and path without a
trailing `/`.

- Empty: the SDK collects and sends nothing, and the app works as usual.
- Malformed: the app stops at startup with a clear error.

| Endpoint | Success | Notes |
|---|---|---|
| `POST /api/logs` | 202 | every kind of event in one batch |
| `POST /v1/traces` | 200 | `application/x-protobuf` or `application/json` |
| `GET /api/logs/config` | 200 with an `ETag`, or 304 | log levels set in the dashboard: `{ "version", "logLevels": [{ "category", "level" }] }` |

Reactions to a response are a must:

| Status | Meaning | The SDK |
|---|---|---|
| 2xx | accepted | removes the batch and lowers the dropped-event count |
| 400 | wrong format | logs one Warning, drops the batch |
| 401 | unknown key | logs one Error until the next success, drops the batch |
| 408, 429, 5xx, network error, timeout | temporary | tries again, honouring `Retry-After` |
| 413 | over 10 MB, also after decompression | logs one Warning, drops the batch |
| 415 | wrong encoding or content type | logs one Warning, drops the batch |

The server accepts no compression other than gzip, and by default 100 requests a second for each key.

## Data format

Field names are camelCase, times are ISO 8601 in UTC, `id` and `batchId` are GUIDs. Optional fields may be
left out.

### Batch

| Field | Meaning |
|---|---|
| `flushedAt` (required) | when it was sent |
| `batchId` | a retry sends the batch as it was, with the same `batchId` and event `id`s; the server uses them to recognise repeats |
| `droppedEvents` | events lost because the queue was full |
| `sdk` | `{ "name", "version", "language" }`, for example `@metriquee/node`, `1.0.0`, `javascript`. `language` selects how stack traces are read when errors are grouped; without it they are read as .NET |
| `environment`, `release`, `host` | apply to every event of the batch |
| `httpEvents`, `exceptionEvents`, `metricsEvents`, `healthEvents`, `logEvents` | the events |

### Events

| Event | Required | Optional |
|---|---|---|
| HTTP | `timestamp`, `path`, `method`, `statusCode`, `durationMs`, `headers`, `traceId` | `id`, `route`, `requestSizeBytes`, `responseSizeBytes`, `requestBody`, `responseBody`, `requestBodyStatus`, `responseBodyStatus`, `requestContentType`, `responseContentType`, `user`, `tags`, `sampleRate` |
| Exception | `timestamp`, `type`, `message`, `stackTrace`, `traceId` | `id`, `innerException`, `path`, `route`, `method`, `user`, `tags`, `handled` |
| Metrics | `timestamp` | `id`, `cpuProcessPercent`, `workingSetBytes`, `managedHeapBytes`, `requestsPerSecond`, and the runtime fields below |
| Health | `timestamp`, `category`, `status`, `entries` | `id` |
| Log | `timestamp`, `level`, `category`, `message` | `id`, `messageTemplate`, `eventId`, `eventName`, `properties`, `exceptionType`, `exception`, `traceId`, `spanId` |

- `headers`: a name and a list of values, `{"accept": ["*/*"]}`.
- `durationMs`: to 0.1 ms.
- `path`: without the query string.
- `route`: the template as `/api/orders/{id}`, with a leading `/`, without a trailing one and without
  constraints. When no route matched it is `null`, and the server generalises the path itself.
- `sampleRate`: only when it is between 0 and 1.
- `stackTrace`: frames only; the type and message are not repeated in the first line. It may be empty.
- `innerException`: `type`, `message`, `stackTrace` and its own `innerException` (`error.cause` in JavaScript).
- `level`: `Trace`, `Debug`, `Information`, `Warning`, `Error`, `Critical`.
- `status`: `Healthy`, `Degraded`, `Unhealthy`.
- Health `entries`: a name and `{ "status", "description", "exceptionMessage", "data", "duration", "intervalSeconds", "lastCheckedAt" }`;
  `duration` is written `hh:mm:ss.fffffff`.

### Runtime metrics

An SDK sends the fields its runtime has and **leaves the others out**, never `null`: servers older than the
`sdk` field reject the whole batch otherwise. The dashboard shows the charts that have data.

| Runtime | Fields |
|---|---|
| .NET | `gen0Collections`, `gen1Collections`, `gen2Collections`, `threadPoolThreadCount`, `threadPoolQueueLength` and the other counters of Metriquee.NetCore |
| Node.js | `eventLoopDelayMs` (average since the last sample), `eventLoopDelayP99Ms` |

## Queue, batches and retries

An SDK never makes a request of the app wait and never stops the app: an event goes to a queue in memory
and is sent in the background. Nothing is written to disk. All of this section is a must.

| Rule | Default |
|---|---|
| Queue size | 10 000 events; when full the oldest is dropped and counted |
| Sending | at 100 events, or every 5 seconds |
| Payload | 2 MB of uncompressed JSON (10 MB at most); a larger one is split in half. A single event goes as it is |
| Compression | gzip |
| Request timeout | 10 seconds |
| Attempts | 3, the first included |
| Wait between attempts | doubles from 1 second, plus up to 50% at random, 30 seconds at most |
| `Retry-After` | seconds or a date; wins over the calculated wait. Over 5 minutes the attempts end at once |
| Pause (circuit breaker) | 30 seconds when the attempts are used up, then doubling, 5 minutes at most |

- An unsent batch is kept with its `batchId`, and the order does not change.
- The SDK logs one Warning when every attempt failed, one Warning when a pause starts and one Information
  when sending resumes. The attempts in between are visible at Debug only.
- `droppedEvents` goes with the first payload and is subtracted only after the server accepted it.
- On shutdown the queue is emptied once: one attempt for each batch, stopping at the first failure.

## Masking and bodies

A sensitive value is replaced with `***` before it leaves the app. The server's own masking is not relied
on. All of this section is a must, since a difference between languages would be a data leak.

### Sensitive names

The default list: `password, passwd, pwd, secret, token, access_token, refresh_token, apikey, api_key,
authorization, cardnumber, cvv, cvc, pin, iban, ssn, otp, privatekey, clientsecret, connectionstring`.

- A name is split into words at characters that are not letters or digits and at camelCase boundaries, then
  lowercased.
- An entry longer than 3 letters is looked for inside the joined words: `userPassword` is masked.
- An entry of 3 letters or fewer matches a whole word only: `card_pin` is masked, `shipping` is not.

### Headers

`Authorization`, `Cookie`, `Set-Cookie`, `X-Api-Key`, `Proxy-Authorization` and every header with a
sensitive name are sent as `["***"]`. Sensitive query parameters are masked in `Referer`.

### Bodies

Bodies are off by default. When they are on:

- At most 32 KB is kept (128 KB is the ceiling), never cut inside a UTF-8 character. Up to 1 MB is read for
  masking.
- Captured types: `application/json`, `*+json`, `text/*`, `application/xml`, `*+xml`,
  `application/x-www-form-urlencoded`. Without a content type the body is not captured.
- Any body that parses as JSON is masked as JSON; a form body is masked pair by pair.

| Case | Text sent | Body status |
|---|---|---|
| whole | the body | `full` |
| cut | its first part | `truncated` |
| binary | `[binary: <type>, <size>]` | `binary` |
| over 1 MB | `[body omitted: <size>]`, or `[body omitted: over 1 MB]` when the size is not known | `too_large` |
| declared JSON that does not parse | `[body omitted: could not be masked]` | `unmaskable` |

Of a multipart body only the names, file names, types and sizes of the parts are sent; values are `***`.
Sizes are written `n B`, `n.n KB`, `n.n MB`, without `.0`.

## What is collected

### Requests and errors

- An HTTP event is sent after the response ended; sizes are the bytes really transferred.
- `excludedPaths` are prefixes, compared without regard to case.
- Sampling always keeps 5xx responses and requests whose error was sent.
- An unhandled error is sent and thrown again as it was; the SDK does not change the response.
- Where the framework answers thrown errors by their status (`NotFoundException` and the like), an error with a
  4xx status is not sent; the request is. The app can still send it with the capture call.
- The same error object is not sent twice.
- A stack trace is cut after 100 lines with `... truncated (N more lines)`.
- The user and tags are put on the HTTP and exception events of that request: 50 tags, keys of 64
  characters, values and user fields of 200. The server drops keys that start with `$` or contain `.`.
- `beforeSend` runs for HTTP and exception events. `false` drops the event; when it throws, the event is
  sent unchanged and a Warning is logged.

### Logs

- Taken from the logger the app already uses. The SDK's own lines are not sent.
- Level rules are read from `GET /api/logs/config` at startup and every 60 seconds. When that fails the last
  ones stay.
- In a category separated by dots the longest matching prefix wins; without a rule it is Information.
- Limits: message 8 KB, exception 32 KB, 40 properties of 1 KB each. A cut text ends with `… [cut]`.
- A property with a sensitive name is masked in the properties and in the message.

### Metrics and health

- Metrics are sent every 30 seconds: CPU percent (divided by the number of cores), memory, heap, requests a
  second and what the runtime offers.
- Health is sent every 60 seconds. Without checks the category is `self` and the status `Healthy`; with checks
  it is `custom` and the worst result. A check may have its own interval. A check that throws is `Unhealthy`.

### Traces

- The official OpenTelemetry SDK of the language is used; a Metriquee SDK only sets it up.
- Sampling follows the parent span, and a ratio when there is none.
- The SDK's own requests and `excludedPaths` are not traced.
- Resource: `service.name`, `service.version`, `deployment.environment.name`, `host.name`.
- The `traceId` of an event is the W3C trace id, which is what links a request, its errors, logs and trace
  in the dashboard.

## API and options

| Operation | .NET | Node.js |
|---|---|---|
| Set up | `AddMetriquee(opts => …)` and `UseMetriquee()` | `init({…})` and the framework integration |
| Send a caught error | `CaptureException(ex, tags)` | `captureException(err, tags)` |
| User | `SetUser(user)` | `setUser(user)` |
| Tag | `SetTag(key, value)` | `setTag(key, value)` |

Outside a request `captureException` sends the error without the request fields.

| Group | Options and defaults |
|---|---|
| Sending | connection string, batch 100, interval 5 s, queue 10 000, payload 2 MB, timeout 10 s, gzip on |
| Environment | environment, release, host |
| HTTP | on, bodies off, `excludedPaths`, sensitive headers, `maskedFields`, content types, `sampleRate` |
| Errors | on, stack traces on, 100 lines, excluded types |
| Metrics | on, 30 s |
| Health | on, 60 s, checks |
| Logs | on |
| Traces | on, `sampleRate` 1.0, spans of outgoing HTTP on, service name |
| Filter | `beforeSend` |

## Fixtures

Each file in [`fixtures`](fixtures) is `{ "about", "cases": [{ "name", "input", "options"?, "expected" }] }`;
`about` explains the fields of that file. Every SDK runs them all in its own tests. A rule that changes is
changed here first, with its fixture.

| File | What it checks |
|---|---|
| [`connection-string.json`](fixtures/connection-string.json) | address and key, empty and malformed strings |
| [`sensitive-names.json`](fixtures/sensitive-names.json) | which names are masked |
| [`query-masking.json`](fixtures/query-masking.json) | query strings and form bodies |
| [`headers.json`](fixtures/headers.json) | header masking |
| [`body.json`](fixtures/body.json) | masking, cutting and status of bodies |
| [`multipart.json`](fixtures/multipart.json) | the summary of a multipart body |
| [`content-types.json`](fixtures/content-types.json) | captured types and the binary marker |
| [`routes.json`](fixtures/routes.json) | route templates |
| [`user-and-tags.json`](fixtures/user-and-tags.json) | limits of the user and tags |
| [`log-rules.json`](fixtures/log-rules.json) | level rules |
| [`log-entries.json`](fixtures/log-entries.json) | masking and limits of log entries |
| [`sending.json`](fixtures/sending.json) | queue, splitting, retries, `Retry-After`, 401, pauses, shutdown |

`sending.json` runs against a fake ingest server and a fake clock, so no test waits for real time. The
sample app of each SDK also runs against a real platform in the end-to-end test of
[metriquee-self-hosted](https://github.com/metriquee/metriquee-self-hosted), which is what checks the JSON
format against the server.
