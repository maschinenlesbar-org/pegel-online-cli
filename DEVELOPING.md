# Developing & integrating

This document covers `pegel-online-cli` as a **TypeScript library**, plus its
architecture, testing and release setup. If you just want to use the
command-line tool, start with the **[README](README.md)** and
**[Usage.md](Usage.md)** instead.

The package ships both a CLI (`pegel`) and a typed API client
(`PegelOnlineClient`) for the
[PEGELONLINE REST API v2](https://www.pegelonline.wsv.de/webservice/dokuRestapi)
(`pegelonline.wsv.de/webservices/rest-api/v2`).

**Design goals**

- **Zero runtime HTTP dependencies** — built on Node's built-in `http`/`https` (no axios, no fetch polyfill).
- **One small dependency** for the CLI: [`commander`](https://github.com/tj/commander.js).
- **Strongly typed** — typed stations, timeseries and measurement shapes.
- **Well tested** — unit tests on Node's built-in test runner (`node --test`), every HTTP response mocked.
- **Read-only, no auth** — the PEGELONLINE API needs no key; this client only reads.

## Build from source

```bash
npm install
npm run build        # compiles every workspace (tsc -b) to its dist/
```

Run the locally built CLI without a global install:

```bash
node apps/cli/dist/src/cli/index.js --help    # or: npm start -- --help
# or, after `npm link --workspace apps/cli`:
pegel --help
```

## Library usage

```ts
import { PegelOnlineClient, PegelApiError } from "@maschinenlesbar.org/pegel-online-cli";

const client = new PegelOnlineClient(); // defaults to https://www.pegelonline.wsv.de

const rhine = await client.stations.list({ waters: "RHEIN", includeCurrentMeasurement: true });
const bonn = await client.stations.get("BONN", { includeTimeseries: true });
const now = await client.timeseries.currentMeasurement("BONN", "W");
const series = await client.timeseries.measurements("BONN", "W", { start: "P3D" });

try {
  await client.stations.get("DOES-NOT-EXIST");
} catch (err) {
  if (err instanceof PegelApiError) console.error(err.status, err.detail);
}
```

### Client options

All fields are optional, and one given as `undefined` means its default, as an omitted one
does (the option and parameter types say `?: T | undefined`, so `{ baseUrl:
process.env.X }` compiles under `exactOptionalPropertyTypes`); the values below are illustrative overrides, **not**
defaults (defaults are `maxRetries: 2`, `maxResponseBytes: 100 MiB`, `timeoutMs:
30_000`, `maxRedirects: 5`). Numeric options must be integers in range —
`timeoutMs` 0..`MAX_TIMEOUT_MS`, `maxRetries` 0..`MAX_RETRIES` (10), `retryDelayMs`
0..`MAX_RETRY_AFTER_MS`, `maxRedirects` 0..20, `maxResponseBytes` 0..2^53-1 — or the
constructor throws `PegelValidationError` (`Invalid option timeoutMs: expected an integer
from 0 to 2147483647, got NaN.`), so `Number(process.env.X)` of an unset variable can't
silently disable the timeout. A `transport` or `sleep` that is not a function, and a
`headers` option that is not an object of sendable header values, are rejected the same
way; so is a station or timeseries id that is not a non-blank string, is "." / "..", or
holds a "/" (sent as `%2F`, a server that decodes it reads more path segments).
Server text in a message (an error `detail`, a transport's error text, a redirect target)
loses its terminal escape sequences, control and format characters, has its whitespace
folded to single spaces, and is cut at 500 characters, never inside a surrogate pair
(`cutText`, exported), so the message stays well-formed and on one line; `PegelApiError.body`
keeps it all. The cleaning reads at most the first 16 384 characters of such a text and is
linear, so a huge or hostile error body costs neither seconds nor the heap. Any other value an own
message quotes from a server answer or the caller's input (a station name, an unknown key,
a header name, a charset) is cut at `MAX_QUOTED_LENGTH` (200, `cutForMessage`, both
exported), so `err.message` stays bounded for a library caller. A value of the caller's that a
refusal quotes (an id, a key, a filter) goes through `quoteValue` (exported): quoted as JSON, with
DEL, C1, U+2028/2029, lone surrogates and every format character (a zero-width space, a soft
hyphen, a bidi control) escaped (`"a\u200bb"`), cut at 200 characters with the "…" after the
closing quote, so an invisible character in a refused value is visible.

```ts
new PegelOnlineClient({
  baseUrl: "https://www.pegelonline.wsv.de",
  timeoutMs: 15_000,
  maxRetries: 3,              // 429 / 503 / resets: linear backoff, longer if Retry-After (<= 30 s) asks
  maxResponseBytes: 50 << 20, // abort responses larger than 50 MiB (0 = unlimited)
  userAgent: "my-app/1.0",
  transport: customTransport, // inject your own HTTP transport
});
```

### Resource groups

`client.stations` (`.list` / `.get` / `.assertUnique`), `client.timeseries` (`.get` /
`.currentMeasurement` / `.measurements`), and `client.waters()`. Characteristic
(gauge-mark) values are available via the `includeCharacteristicValues` embed on
`.get` / `.list`; forecast series (`WV`) via `includeForecastTimeseries`
(`StationIncludeParams`, station methods only — `timeseries.get` rejects it). On those
two station methods, `includeCurrentMeasurement`, `includeCharacteristicValues` and
`includeForecastTimeseries` imply `includeTimeseries: true` unless it is set
explicitly: the API nests all three inside the timeseries list and drops them without
it. A forecast series' metadata carries `start`/`end` (the forecast window), and its
`timeseries.measurements(station, "WV")` points carry `initialized` and `type`
(`ForecastType`: `forecast` | `estimate`); `currentMeasurement(station, "WV")` is a 404.

## Architecture

The repository is an **npm workspace** with two folders: `apps/` holds the programs it
publishes, `packages/` the libraries they are built from.

```
package.json         # private workspace manifest: no version, never packed
apps/cli/            # @maschinenlesbar.org/pegel-online-cli — the published package
  package.json       # its version, bin, files (no workspace package in dependencies)
  src/index.ts       # library entry: re-exports @maschinenlesbar.org/pegel-online-client
  src/cli/           # the CLI (below)
  test/              # CLI tests and every conformance-*.test.ts
packages/client/     # @maschinenlesbar.org/pegel-online-client — private, shipped inside the CLI's tarball
  src/               # the API client (below)
  test/              # tests that only touch the client, + the transport helpers
tools/pack/          # prepack/postpack: ship the client (dist/node_modules) and commander in the tarball
tools/bump.mjs       # version bump + commit + tag (npm run bump)
tsconfig.docs.json   # TypeDoc only: the package entry, with the client read from its sources
```

- **The client is its own package** so a later MCP app can share it with the CLI. It is
  never published on its own: `apps/cli`'s `prepack` copies it into
  `apps/cli/dist/node_modules/`, where the CLI's imports find it, and the tarball ships it
  as plain files — so npm lists only commander (bundled) as a dependency, never the
  private client. `apps/cli/package.json` therefore doesn't name the client; prepack finds
  it through `apps/cli/tsconfig.json`'s project references. The library
  entry re-exports the client's `"."`, so `import { PegelOnlineClient } from
  "@maschinenlesbar.org/pegel-online-cli"` is unchanged.
- **The client's exports:** `"."` is the public library surface (`src/index.ts`);
  `"./internal/*"` maps to any module (`…/pegel-online-client/internal/engine`) for what the
  CLI needs beyond that; `"./test/*"` reaches the client's test helpers from the CLI's
  tests (not bundled). Only `"."` is part of the library.
- **Dependencies point one way:** the app depends on the client, the client on nothing
  in the workspace.
- **The version lives in `apps/cli/package.json`.** The root has none; a plain
  `npm version` at the root is refused. Release with `npm run bump -- <patch|minor|major>`,
  which bumps the app, commits (the bare version as the message) and tags `vX.Y.Z`.
- **TypeScript:** `tsconfig.base.json` holds the compiler options; every workspace has a
  `tsconfig.json` (`src/`) and a `tsconfig.test.json` (`test/`), and the root
  `tsconfig.json`/`tsconfig.test.json` reference them, built with `tsc -b`.

The client (`packages/client/src/`) and the CLI (`apps/cli/src/`):

```
packages/client/src/
    types.ts     # Station / TimeseriesInfo / CurrentMeasurement / Measurement + param objects
    query.ts     # dependency-free query-string builder
    http.ts      # the Transport interface + default node:http/https transport
    engine.ts    # URL building, retry/backoff, redirects, JSON decoding, error mapping
    errors.ts    # PegelError / PegelApiError / PegelNetworkError / PegelParseError / PegelValidationError
    validate.ts  # input rules (Problem functions) + assertValid, shared by library and CLI
    client.ts    # PegelOnlineClient — stations + timeseries resources over the engine
    index.ts     # the client's public surface (the library entry re-exports it)
apps/cli/src/cli/
    io.ts        # injectable I/O seam (stdout/stderr), the logger and the clock
    log.ts       # the stderr log: records with ts, level, topic; --log-format text|jsonl
    shared.ts    # option parsers, global-option resolver, JSON renderer
    commands/    # stations + timeseries/measurements/waters
    program.ts   # assembles the commander program from injectable deps
    run.ts       # parses argv -> exit code (no process.exit; testable)
    index.ts     # #! bin shim
```

**Design notes**

- The HTTP layer is a single `Transport` function (`(req) => Promise<HttpResponse>`). The default
  uses `node:http`/`node:https`; tests inject a mock. This keeps the client free of any HTTP framework.
- The CLI is built around injectable `CliDeps` (client factory + I/O), so the whole program can be
  driven in-process by tests with a mocked client and captured output — no subprocesses.
- The engine follows HTTP redirects, so trailing-slash and host normalisations are handled transparently.
- JSON output (`renderJson`, `cli/shared.ts`): an answer that can't be printed is an
  `OutputError` (an ERROR record of `pegel.output`, exit 1) that names the cause: "nested too
  deeply" for a stack overflow, "too large (more than 536870888 characters of JSON)" for a text
  past V8's longest string; "try --compact" is added only when the compact form of that very
  answer prints (probed, since it depends on the Node version and the stack). `--compact` takes V8's fast path (`JSON.stringify(value)`),
  the only one that prints very deep nesting on Node 26, unless the answer holds a string or key
  of 64 Mi characters or more (`holdsHugeString`, iterative, linear and without an allocation
  per value): on such a string from `JSON.parse` the fast
  path aborts the process on Node 26, so it goes through the gap path (an empty gap, same text).
  Both forms escape what `JSON.stringify` leaves raw although a terminal acts on it
  (`escapeControlChars`): DEL, C1 (U+0080–U+009F) and the bidi controls (`isBidiControl`:
  U+061C, U+200E, U+200F, U+202A–U+202E, U+2066–U+2069), as `\uXXXX`. Each becomes six
  characters, so the escaped length is counted first: past V8's longest string it is an
  `OutputError` ("The answer is too large to print (N characters once its control characters are
  escaped)."), and otherwise the text is built in 64 Ki chunks joined once, never one `+=` per
  character (that crashed the process with a heap out-of-memory error on 90 MB of DEL).

### Library & technical terms

**API client (`PegelOnlineClient`).** [`packages/client/src/client.ts`](packages/client/src/client.ts) — the typed,
resource-grouped wrapper over the API. Usable as a library independently of the CLI. Exposes
`stations`, `timeseries` and the `waters()` method.

**Resource group.** A cohesive set of client methods for one part of the API
(`client.stations`, `client.timeseries`) and the matching top-level CLI command.

**Request engine (`RequestEngine`).** [`packages/client/src/engine.ts`](packages/client/src/engine.ts)
— builds URLs, serialises queries, applies retry/backoff, follows redirects,
decodes JSON and maps errors. Sits between the client's resource methods and the transport.
`DEFAULT_BASE_URL` is `https://www.pegelonline.wsv.de`.

**Transport.** A single function `(HttpRequest) => Promise<HttpResponse>`
([`packages/client/src/http.ts`](packages/client/src/http.ts)). The default (`nodeHttpTransport`) uses Node's
built-in `http`/`https`; tests inject a mock. This is the only HTTP seam.

**Retry / backoff.** Transient `429` (rate limit) and `503` responses are retried automatically,
up to `maxRetries` (default `2`; CLI `--max-retries`, `0`–`10`). So is a reset connection
(`isTransientNetworkError`: `ECONNRESET`/`EPIPE`/`ECONNABORTED` or undici's `UND_ERR_SOCKET`
anywhere in the error's `cause` chain), with the linear backoff, for `GET`/`HEAD` only;
a refused connection, a DNS failure and a timeout are not retried. Each retry waits
`retryDelayMs * attempt` (200 ms, 400 ms, …). A `Retry-After` (`parseRetryAfter`:
delay-seconds or an IMF-fixdate, anything else is ignored) can make that wait longer, never
shorter: `Retry-After: 0` or a date in the past still waits the backoff, so retries never
burst. A `Retry-After` above `MAX_RETRY_AFTER_MS` (30 s) is not retried: the error surfaces at
once, its message names the requested wait, and `PegelApiError.retryAfterMs` holds it.
`PegelApiError` exposes `isRetryable` for exactly these statuses.

Each retry is announced: the engine option `onRetry(event: RetryEvent)` (exported type:
`{ retry` (1-based), `maxRetries`, `delayMs`, `status?` (absent for a reset), `url` (userinfo
redacted) `}`) is called once per retry right before the sleep, never when there is none, and
a throw in it is swallowed. The CLI's `action()` sets it to log one `WARN` record of
`pegel.http`, `HTTP 503 from <host>: retry 1 of 3 in 2 s` (`retryMessage`; host only, whole
seconds, ms under 1 s). Tests: `apps/cli/test/retry-log.test.ts`.

**Redirects.** The engine follows up to `maxRedirects` (default `5`) HTTP redirects
(301/302/303/307/308), resolving `Location` relative to the current URL. Any other 3xx,
a missing or malformed `Location` and a hop past the limit surface as a `PegelApiError`
whose `location` field and message name the target (`redirect to <url> not followed`,
plus `(stopped after N redirects)` at the limit; resolved, userinfo redacted,
sanitised). A Location is scrubbed of the base URL's credentials as sent, before it is
resolved (resolving re-spells it: `'` becomes `%27` in a query), and so is the URL every later
message names after a followed redirect (the API error's `url`, a network failure, `onRetry`):
a server's Location may echo the password in its path or query. When a hop
crosses to a different **origin** (scheme + host + port) — including a same-host
`https:` -> `http:` downgrade — credential-bearing headers (`Authorization`, `Cookie`,
`X-API-Key`, `Proxy-Authorization`) are stripped, case-insensitively, before the next
request. This client is keyless and sets none, but the guard is unconditional so a
library consumer that adds one via `headers` is protected. The base URL's userinfo (sent
as Basic auth) follows the same rule: a redirect on the same origin keeps it — an absolute
`Location` too, not only a relative one — and one to another origin, an `http:` -> `https:`
upgrade included, drops it. If the request then fails with 401 or 403, the message says the
redirect dropped the credentials (for http -> https: "use an https base URL"). Transports
must not follow redirects themselves: `HttpRequest.redirect` is `"manual"` (pass it to
`fetch`), and a response whose `url` lies on another origin than the request is rejected as
a `PegelNetworkError`.

**maxResponseBytes.** A hard cap on response body size to defend against memory exhaustion
(default 100 MiB; `0` = unlimited). CLI: `--max-response-bytes`. The default transport aborts
as soon as the cap is passed; the engine also checks the body any transport returns, so the
cap holds for custom transports too. The message names both the option and the flag. Small
chunks are joined as they arrive (at most 1024 of them or 64 KiB), so the memory an answer
holds follows its bytes, not the number of chunks a server sends it in.

**timeoutMs.** A deadline for the whole request, response body included (default 30 s;
`0` disables). The engine enforces it itself, for every transport: the transport gets an
`AbortSignal` (`HttpRequest.signal`) that fires at the deadline, with the timeout error as its
reason, and the call rejects then with a `PegelNetworkError` whether the transport stops or not,
so a `fetch` or `node:http` transport can't hang a caller. A timed-out request is not retried.
The built-in transport stops on that signal with its reason, and on a signal another caller
aborted (the MCP server's limiter adds a tool call's deadline and cancellation) with "Request
aborted by its caller before it finished": never a timeout that didn't fire.

**Custom transports.** A transport may return the body as a Buffer, any `ArrayBuffer` view
(fetch's `Uint8Array`, from any realm) or an `ArrayBuffer`, and the headers as a plain record
in any letter case, a `Headers` object or a `Map` (`Retry-After` and `Location` are found in
all of them). Whatever it throws, and a response without a usable `status` (100–599),
`headers` or `body`, becomes a `PegelNetworkError` whose message names the request
(`GET <url> failed: socket hang up`), with the original as `cause`. A redirect to anything
but `http:`/`https:` (`file:`, `data:`, `javascript:`) is refused before the transport is
called.

**RawResponse.** The low-level result of a request: `{ data: Buffer, contentType, contentEncoding, status }` —
raw bytes, never lossily decoded. Exported for completeness; endpoints return decoded JSON. `getJson` decodes the
bytes by the charset the `Content-Type` names (UTF-8 when it names none; a byte order mark is
dropped); an unknown charset label is a `PegelParseError`. Text is never changed silently:
bytes that are not valid in the charset (a `fatal` decoder first, then a replacing one that
counts) and lone surrogates written as JSON escapes (`\ud800`, `wellFormedEscapes`) become
U+FFFD, and the engine option `onWarning(message)` is told how many (`GET <url>: 2 characters
of the answer were not valid text (invalid bytes or a lone surrogate) and replaced with
U+FFFD.`); the CLI's `action()` logs it as a `WARN` record of `pegel.api`. One bad character
never sinks a whole answer, and the printed JSON stays readable for `jq`. A body too large to be one
string (512 MB and more, possible with `maxResponseBytes: 0`) is a `PegelParseError` too: `GET
<url>: the answer is too large to read as text (N bytes; the longest string is 536870888
characters).` (V8's `ERR_STRING_TOO_LONG` used to escape as a plain Error, "Unexpected error");
an error status with such a body keeps its `PegelApiError`, without the body.

**Query builder (`buildQueryString`).** [`packages/client/src/query.ts`](packages/client/src/query.ts) — a
dependency-free serialiser: omits `undefined`/`null`, repeats keys for arrays, renders booleans
as `true`/`false`, dates as ISO-8601, and encodes spaces as `%20` (not `+`).

**CliDeps / CliIO.** The dependency-injection seam for the CLI
([`apps/cli/src/cli/io.ts`](apps/cli/src/cli/io.ts)): a client factory plus an I/O object (`out`/`err`). Lets the
whole CLI run in tests with a mocked client and captured output — no subprocess.

**Error types.** [`packages/client/src/errors.ts`](packages/client/src/errors.ts):
`PegelApiError` (non-2xx; carries `status`, `detail`, `url`, `method`, `body`),
`PegelNetworkError` (transport failure/timeout — whatever a custom transport throws —,
an invalid transport response, a body over `maxResponseBytes`, and the default
transport's per-hop scheme check), `PegelParseError` (bad JSON, an unknown charset, a number
`JSON.parse` can't carry exactly — past 2^53 printed differently from how it was written
(`12345678901234567890`), out of a double's range (`1e400`), too small for one (`1e-400`) or
a subnormal that would print changed (`3e-324` became `5e-324`; `5e-324` and `1e-310` pass):
`GET <url>: the number <N> cannot be represented exactly.`; a library
caller whose server sends a member past 2^53 (a 64-bit id) declares it with the engine option
`bigIntegerKeys` (a set of member names, none by default), and the value of a declared member is
then delivered as its exact literal, a string (`"1858054135406919680"`), whatever its size, while
every other number keeps the rule; `scanNumbers` does both in one linear pass that skips strings,
with no reviver; pegel declares none — or a 2xx
answer without the documented shape: every method checks it — an array of waters or
stations with string `shortname`/`longname`/`uuid` (asked for with their series, each with its
`timeseries` list: one without read as a gauge without a W series), a station or timeseries object, a
measurement with a string `timestamp` and a numeric or `null` `value`, also where a series embeds
its current one (a reading without a time read as fresh, `"99999"` as text passed the placeholder
check) — so `null`, `{}`, an
error envelope or a proxy page is never returned as data; an empty body is one too, and so is
a compressed one, named by its Content-Encoding, since the client does not decompress; and a
station list with stations outside its `waters` or `fuzzyId` filter, which an upstream that
ignored the filter sends: `GET <url>: the answer lists 18 of 20 stations outside the filter
waters="MOSEL": PEGELONLINE did not apply the filter, so the list is not used.`). Every
error about an answer names the request, method and URL (`describeUrl`: absolute, userinfo
redacted, cut at 500 characters): `GET <url>: the answer is not valid JSON (expected JSON, got
Content-Type "text/html").`, `GET <url>: empty response body.`, `GET <url>: unsupported response
charset "…".`, `GET <url>: unexpected response shape: expected a measurement object.`),
`PegelValidationError` (an input rejected before any request), all extending the
base `PegelError`.

**Input validation.** [`packages/client/src/validate.ts`](packages/client/src/validate.ts) holds the
library's input rules as pure `<thing>Problem(value)` functions, which return the
reason a value is invalid or `undefined`. The client enforces them with
`assertValid(name, value, problem)` before any request, so a rejected input sends
nothing: it throws (from a constructor) or rejects (from a method) with
`PegelValidationError` and the message `Invalid <name>: <reason>`. The rules so far:

- **Every value that goes into a request passes one rule for its kind** (decision D8 of the
  2026-10-21 fix round), each exported:
  - `tokenProblem` + `normalizeToken` for what the API compares exactly: `waters`, `start`,
    `end`, each `ids` entry, and (through `idProblem`/`stationIdProblem`) the station and
    timeseries ids in the path. Trimmed and NFC; refused when blank or only invisible
    characters and combining marks (`isBlank`), with a lone surrogate (encodeURIComponent threw
    a raw `URIError` on one, URLSearchParams sent U+FFFD), or with any control or format
    character (a zero-width space, ZWJ, a soft hyphen, a bidi control).
  - `textProblem` + `normalizeText` for the free-text `fuzzyId`: the same, but ZWJ/ZWNJ and an
    inner TAB, LF or CR are allowed.
  - `idProblem` adds no "/" and not "." / ".." for a path id; `stationIdProblem` adds the hint
    to use the number or uuid, and no ",": a name is looked up as `ids=<name>`, where the API
    splits at the comma (`"NEUSTADT,"` found both NEUSTADTs, `","` downloaded every station).
  - `splitList` + `listProblem` for a comma list: the CLI's `--ids` value is split at commas
    (`parseList`) and may be repeated; every item is checked on its own, an empty or invisible
    item is refused (`item 2 of 3: …`), never dropped. In the library `idListProblem` refuses an
    empty `ids` array and an entry with a comma (`stations.list({ ids: [","] })` listed every
    station, `["BONN,KÖLN"]` gave a false "matched no station" note).
  The API reads an empty parameter as no filter, so a blank value would silently return every
  station or the default window. A refusal quotes the value with `quoteValue`, so an invisible
  character shows escaped (`\u200b`); the CLI escapes commander's own echo of a rejected value
  the same way (`escapeTerminalText` in `run.ts`).
- **Base URL** (`baseUrlProblem`, applied by the exported `validateBaseUrl`): the
  constructor rejects, in this order, a `baseUrl` with surrounding whitespace or any
  whitespace/control character inside (`baseUrlWhitespaceProblem`), one that is not
  an absolute URL, a scheme other than `http:`/`https:`, a query or fragment, a backslash
  (WHATWG ends an http(s) host at one, so `https://u:pw@a.example\@b.example` would be read as
  two different hosts), a `%` in the user name or password that doesn't start a valid escape
  (Node would fail to decode it for the Authorization header at request time; write a literal
  `%` as `%25`), and a scheme not followed by exactly `//` and the host (`http:host`,
  `http:/host`, `http:///host`: `Expected an absolute http(s) URL ("https://" and the
  host).`; WHATWG repairs them silently into another host than the one typed).
  It checks the raw value, before trailing slashes are stripped: `new URL()` would
  trim or strip whitespace silently (`"https://h/ "` must not pass as `https://h`). Requests
  then go to the base URL as WHATWG parses it (`new URL(baseUrl).href` without trailing
  slashes: the host lower-cased, a default port dropped, the path percent-encoded where WHATWG
  does it), the reading every check makes, so a transport that reads the URL as text reaches
  the same host; messages show that spelling. `credentialsIn` reads a userinfo as WHATWG
  does: after any slashes and backslashes a special scheme skips (`http:///u:pw@h`,
  `https:\\u:pw@h`), and up to a backslash. A bad base URL is a
  `PegelValidationError`, not a `PegelNetworkError`; the CLI's `--base-url` parser
  uses the same rule and messages. The reasons never repeat the value. The CLI also
  redacts on output: `run.ts` (`redactionFor`, `withRedactedOutput`) takes the exact
  userinfo of every URL in every argument (`credentialsIn`, exported; a base URL is read as a URL however its scheme is typed,
`typedUrlCredentials`: missing, `alice:pw@host`, or mistyped, `http//alice:pw@host` with the
colon left out, whose userinfo is everything between the first slashes and the last `@`, on the argument and on
  the rest of it from wherever a scheme starts inside it, `urlsWithin`: a padded value, one
  after a dash, inside a `--fuzzy-id` phrase or an `--ids` item; and its percent-encoded form
  with the `@`, as a request URL in an error record carries it) and replaces it with `***` in
  everything it prints — commander's usage errors, which echo rejected values, and its
  own messages — so a password with spaces, quotes, `#`, `?` or `/` is caught as well as
  an ordinary one. Each `://` is found with `indexOf` and its scheme by walking back, so the search stays linear in a long argument, and at most 64 URLs are read from one argument. Only a URL that starts with a scheme counts (a bare `a:b@c` is a
  station id, a User-Agent or a typed value as often as a credential), except as the
  `--base-url` value, where a `user:password@host` typed without its scheme is still a
  credential. The log replaces it in each record's *message*, before the record is
  cut and escaped, and writes it to the raw stderr: the frame (time, level, topic) is
  never touched, and a password with DEL, C1 or bidi characters is matched in its raw
  form. `redactUrl` falls back to the same text-based cut
  (`redactCredentials`, exported) for a value that doesn't parse as a URL. In the library, the
  engine keeps the base URL (and any `headers` a caller adds) in real `#private` fields,
  so `console.log(client)`, `util.inspect` and `JSON.stringify` never show them, and it
  scrubs the base URL's userinfo (raw and percent-decoded) from error bodies, details,
  transport error text and the `cause` chain it attaches — and with it the forms a server
  echoes it back in (`echoedCredentialForms`, exported): the `Authorization: Basic` value,
  the decoded `user:password`, and the password alone from 4 characters on (for a userinfo
  without a password, `https://TOKEN@host`, the user name is the secret: Basic `TOKEN:`,
  `TOKEN:` and the token)
  (`redactSecrets`, exported), each also as it is spelled in a URL (percent-encoded) and for
  the userinfo both as typed and as WHATWG sends it. An error's `detail` is scrubbed again
  after it is decoded from the JSON body, so a server that echoes the credential with JSON
  escapes (`\"`, `\/`, `\u00e4`) cannot slip it into `.detail` or `.message`; for the same
  reason `PegelApiError.body`, a JSON body with an escape that hides a credential, is kept as
  its decoded JSON written again (`JSON.stringify`) with the credential scrubbed, and as `""`
  when it is nested too deeply to write again. A value of an answer that a message quotes (the
  stations of `PegelAmbiguousStationError`, a Content-Type, Content-Encoding or charset) is
  scrubbed before it is cleaned or cut (`RequestEngine.scrubServerValue`, public, for API code):
  a cut first could split a password and leave its prefix. The CLI replaces the Basic value and the pair on stdout and
  stderr, the bare password on stderr only (on stdout a short password may well occur in
  the data).
- **Cleartext base URL** (`cleartextProblem(baseUrl, secrets = [])`, exported): returns
  one sentence when requests to `baseUrl` would travel unencrypted — `requests to <host>
  are sent unencrypted (http:, not https:)`, or `the base URL's credentials are sent
  unencrypted to <host> (http:, not https:)` when it carries userinfo (other secrets'
  noun phrases in `secrets` are joined with "and") — and `undefined` for `https:`, an
  unparseable URL and a loopback host (`localhost`, 127.0.0.0/8, `::1`). `<host>` is
  `url.host`; the sentence never holds a password. It is advice, not a rule: the engine
  still accepts `http:`. The CLI's `action()` (`cli/shared.ts`) prints it once per run
  as a `WARN` record of `pegel.http` on stderr before the client is built; help, version and
  usage errors never reach an action, and stdout and the exit code are unchanged.
- **User-Agent** (`headerValueProblem`): only an omitted `userAgent` selects the
  default `pegel-online-cli`. An explicit value must not be blank (it would replace
  the default with an empty header) and must not contain a control character other
  than tab or a character above U+00FF, which an HTTP header cannot carry (CR/LF
  would also allow header injection). The CLI's `--user-agent` parser uses the same
  rule.

- **Normalised ids and filters** (`normalizeInput`): every station and timeseries id,
  `ids` entry, `waters`, `fuzzyId`, `start` and `end` is sent trimmed and composed (NFC).
  The API matches them exactly, so `"RHEIN "` used to list no station and `"BONN "` was a
  404; no upstream name begins or ends with whitespace. Where the client compares a name
  itself (`stationListNotes`, `stations.assertUnique`), both sides are in that form, so a
  name the server sends decomposed or padded is still the same name.
- **Parameter keys** (`knownKeysProblem`, `optionalBooleanProblem`): every method's
  parameter object, and the constructor's options, may hold only the documented keys; a
  misspelled one (`water`, `fuzzyID`, `timeout`), `__proto__` or `constructor` is a
  `PegelValidationError` naming a close match, instead of being dropped (which listed
  every station). The include flags must be booleans.
- **Filters that matched nothing** (`stationListNotes(params, stations)`): the API drops
  an unknown `ids` entry and answers an unknown `waters`/`fuzzyId` with `[]`, all with
  HTTP 200. This function returns those filter values (`{ kind: "unmatched", filter,
  value }`), and — when the call looked stations up by name (`ids`, `fuzzyId`) — every
  shortname two returned stations share (`{ kind: "ambiguous", name, stations }`;
  `NEUSTADT` names a LEINE and an OSTSEE gauge, and the API answers a lookup by that name
  with one of them). The CLI logs them as `INFO` records of `pegel.api` on stderr and exits 0.
- **Ambiguous station names** (`stations.assertUnique(station)`, `isUnambiguousStationId`,
  `PegelAmbiguousStationError`): the per-station methods (`stations.get`, `timeseries.*`)
  send a name as given and make no extra request. `assertUnique` checks it first: a uuid
  or number (digits only) passes without a request; a name is looked up with
  `stations.list({ ids: [name] })`, and when two or more returned stations carry it (by
  uuid, number, shortname or longname, ignoring case) it rejects with
  `PegelAmbiguousStationError` (a `PegelValidationError`; `.station`, and `.stations` as
  `StationChoice` objects with water, number and uuid, the base URL's credentials scrubbed from
  each field). The CLI calls it before
  `stations get`, `timeseries`, `current` and `measurements`, so a name costs one extra
  request and an ambiguous one exits 2 without the per-station request. The message
  quotes each station's shortname, water, number and uuid — the server's text — through
  `serverTextForMessage` (exported, also used by `describeStationChoice` and the CLI's
  note): white space folded to one space, control and bidi characters dropped, cut at 200
  characters, so a hostile mirror can't split the message into a forged log record or
  steer the terminal. It lists at most `MAX_LISTED_STATIONS` (10) stations and counts
  the rest (`… (490 more)`, `describeStationChoices`, exported), and leaves out a field
  that is not a string (a station without a `number`) instead of printing `undefined`.
  `.stations` keeps them all, with the fields as the server sent them (a `water` that is
  not a string is left out).

The CLI's
commander parsers call the same functions, so a rule exists once; a single-value option
given twice is a usage error (`once` in `cli/shared.ts`) rather than the last one winning; `run.ts` maps a
`PegelValidationError` raised during an action to the usage exit code 2, logged as an
`ERROR` record of `pegel.cli`.

## Testing

```bash
npm test          # builds, then runs `node --test` over each workspace's dist/test
npm run coverage  # the same tests in one run, with a coverage report
node --test apps/cli/dist/test/cli.test.js   # one file, after a build
```

The client's tests are in `packages/client/test/` (`query`, `http`, `engine`, `client`, `types`),
everything that drives the CLI is in `apps/cli/test/`.

- **`query.test.ts`** — query-string serialisation.
- **`http.test.ts`** — the default transport against a real loopback `http.createServer`.
- **`engine.test.ts`** — URL building, JSON decoding, error mapping, 429/503 retry — mocked transport.
- **`client.test.ts`** — every endpoint's method/URL/query mapping — mocked transport.
- **`types.test.ts`** — a consumer compiled by `tsc` with `exactOptionalPropertyTypes` (it starts
  a process, so it gets 30 s), and every option given as `undefined` meaning its default.
- **`cli.test.ts`** — end-to-end command parsing, validation and exit codes — mocked client.
- **`validate.test.ts`** — the input rules and `assertValid`.
- **`io.test.ts`** — `handleOutputErrors` and `stderrAfterStdout` on fake streams: the
  pipe cases, a stdout write error as an ERROR record of `pegel.output`, and a record
  held behind stdout's backlog; and `stdoutWriter`, which writes every byte to a stdout that is
  a regular file or reports the error.
- **`log.test.ts`** — the record helpers of `apps/cli/src/cli/log.ts` on their own
  (`escapeForRecord`, `formatLogRecord`, `installWarningLog`); the CLI-level checks are P23's.
- **Parity tests** use `parity()` from `apps/cli/test/helpers.ts`: one input through `run()` and through
  the library call on recording mock transports; both must reject without a request, or both
  send the same request.
- **`conformance-p*.test.ts`** — the shared checks of the 2026-10-05 fix patterns, copied
  across the maschinenlesbar.org CLIs with only their adapter block changed: P1 (credentials
  in CLI output), P2 (in logged clients and errors), P3 (credentials across redirects), P4
  (base-URL rules; the P19 case is skipped — pegel reads no environment variable), P5 (the
  transport contract), P6 (retry policy), P7 (pipes and exit codes, runs the built bin), P8/P9/P13
  (charset, response shapes, validation errors), P10 (strict filters), and, from the
  2026-10-06 follow-up round, P20 (the stderr warning for a plain-`http:` base URL; the
  environment and other-secret cases are skipped — pegel reads no environment variable
  and sends no key) and P21 (every relative link in `README.md`, which npmjs.com shows, points
  to a file `package.json` `files` ships; a document the tarball leaves out is linked by its
  `https://github.com/maschinenlesbar-org/pegel-online-cli/blob/main/…` URL), and P23 (the
  stderr log: records with timestamp, level and topic, `--log-format text|jsonl`), and, from the
  2026-10-21 kit rollout, P24 (a corpus of tricky inputs through every query value — `--waters`,
  `--fuzzy-id`, `--start`, `--end` —, the `[timeseries]` path id and the `--ids` list item by
  item: canonical or refused, refusals showing an invisible character escaped, alike in CLI
  and library; the `<station>` id is not listed, since a name costs a lookup first) and P25 (a
  number the answer can't carry exactly, and an empty answer, are errors), P26 output integrity
  (stdout redirected to a file and cut short is an `ERROR` record, exit 1; its `-o` tests are
  skipped, `HAS_OUTPUT_OPTION = false`: pegel has no `-o`), and, from the 2026-10-21 fix round, P27
  (`conformance-p27-big-and-odd-answers`: the built bin under a small heap prints a large flat
  answer with `--compact`, an answer full of DEL characters escaped or, past V8's longest
  string, as one ERROR record; a lone surrogate or invalid bytes are replaced with U+FFFD and
  reported in a WARN record, on the CLI and in the library; an answer in two million one-byte
  chunks is read within a 256 MB heap). They use `kitParity` (`apps/cli/test/helpers.ts`), `parity` with
  the library's error named by its class. `validFor()` in
  `packages/client/test/helpers.ts` answers any endpoint with a body of its documented shape.

From the security audit 2026-10-27 (reference `create-cli-template`): P28 hostile error answers
(a number with a long run of zeros and an error of unterminated control-string introducers are
handled in linear time; a 16 MB error message and millions of lone surrogate escapes stay within
a small heap, run with the built bin; the base URL's credentials are scrubbed from decoded server
text and from a redirect's Location, which this client follows: `REDIRECT_ERROR` is its
redirect-limit message; the 2xx-quote case is skipped, `quotedBody` undefined, since its call,
`waters`, quotes no server value — the ambiguous-station error's scrub is a client test), P29
base-URL credentials (a token userinfo is scrubbed, a backslash or a scheme without `//` and the
host is refused, requests go to the parsed host, the redaction of stdout is linear; the glued-URL
case is skipped, since stdout is redacted by exact match only), P30 output links (all skipped,
`HAS_OUTPUT_OPTION = false`) and P31 the release pipeline (`release.yml` and `tools/sbom/` read as
text). P28's bin runs start a process (30 s).

## Continuous integration

GitHub Actions workflows under `.github/workflows/`:

- **ci.yml** — type-check, build and test on Node 22/24/26 for every push and PR; then pack each
  published app (the CLI and the MCP server), check the pack left nothing behind, install it
  globally with the registry out of reach and run its bins; `interop` runs the MCP server against
  the official client. **images.yml** builds, smoke-tests and scans both container images on every
  push and weekly (see [Container image](#container-image)).
- **release.yml** — on a `v*` tag (made by `npm run bump`), in three jobs: `pack`, read-only —
  verify the tag matches `apps/cli/package.json`, changelog, test, `npm pack --workspace
  apps/cli`, the tarball's and the notes' sha256 as job outputs; `sbom`, read-only — the two
  CycloneDX SBOMs scoped to the `apps/cli` workspace, from the tool locked in `tools/sbom/`
  (`npm ci --ignore-scripts --prefix tools/sbom`, never `npx`); `release`, the only job with
  `contents: write` — checks the downloaded files against those digests and runs only
  `gh release create` (tarball, both SBOMs, changelog). To update the SBOM tool, change its
  version in `tools/sbom/package.json` and run `npm install --package-lock-only
  --ignore-scripts` there; don't chain that install into an npm script, as for `tools/docs`.
- **publish.yml** — manual dispatch from the release tag (`gh workflow run publish.yml --ref vX.Y.Z`; the version is the tag's): both release tarballs to npm via OIDC **Trusted Publishing** (no stored `NPM_TOKEN`) with provenance, and both image archives to ghcr.io (see [Container image](#container-image)).
- **docs.yml** — build the project website (`site/`, English and German) with the TypeDoc API docs
  under `/api/`, and deploy both to GitHub Pages on each `v*` tag.
  TypeDoc runs from the isolated, lockfile-pinned `tools/docs/` toolchain because it
  needs the TypeScript 6 compiler API, which TypeScript 7 no longer ships; locally,
  run `npm ci --prefix tools/docs` once before `npm run docs`.

## MCP server (apps/mcp)

`apps/mcp` is the second published app, `@maschinenlesbar.org/pegel-online-mcp` (bin
`pegel-mcp`), released in lockstep with the CLI: `npm run bump` bumps every
published app under `apps/` together, one version, one tag. Its npm README is the root
`MCP.md` (prepack packs `<APP>.md` for an app that has one).

| Module | Role |
|---|---|
| `packages/client/src/operations.ts` | The skills' use cases as library functions (getWaterLevels, getLevelTrend, getRiverOverview, getStationsMap, plus listWaters, listStations, getStationDetail and getMeasurements), with their traps built in: the unit comes from the series (canal gauges publish m+NN, not cm); the verdict comes from stateMnwMhw, and `commented` is a gauge fault with the operator's comment, `out-dated` no current reading, `unknown` no flood reference, none of them normal, and a state none of the documented six (or none on a W series) `state-not-understood`, never "no flood reference"; a reading over two hours old is stale, one stamped more than 5 minutes ahead of the clock is flagged (`aheadMinutes`), neither the level now; the 99999 placeholder is no value; a name several gauges carry (NEUSTADT) is ambiguous, never picked; a water name resolves from shortname, long name, English name or a part; each river's km run their own way (Danube down, Mosel, Main, Neckar, Saar up from the mouth, the Weser in two chainages); gauges without coordinates are left off a map and named. Public API of both packages. |
| `packages/log` | The log records (text/jsonl), shared by both apps; `createLogger({ program })`. |
| `src/mcp/tools.ts` | This repo's: the eight tools (flat input schemas with limits, no root combinators; one object output schema each; descriptions under 2000 characters), the instructions, the licence, the hints the server's messages give. A result's `source` is the request it came from: where a name is resolved first (a water, a gauge's uuid), `run` records the resolved request for `source` to read back. |
| `src/mcp/api.ts` | This repo's: how the kit reaches the client (`PegelOnlineClient` as `Client`, `PegelError` as `ClientError`, `PegelNetworkError` as `NetworkError`, …); `apiBase` is the base URL plus `/webservices/rest-api/v2`, which every request goes under. This client is built without credentials, so it exports no `CHECK_CLIENT_OPTIONS`: `config.ts` builds one at start to check `--base-url` and `--user-agent`, so a value the client's constructor refuses is a usage error (exit 2), never a crash. |
| `src/mcp/server.ts` | The McpServer factory, the tool types, `callTool`: deadline (`--call-timeout`, after which a tool has a moment to answer with the part it has read) plus the client's cancellation, cleaned (a text over 2000 characters cut with a mark and `truncated`; a tool that passes long text on purpose allows more with `maxFieldLength`) and fitted answers, `source` naming another origin a redirect fetched the answer from (the limiter notes each hop of this client, which follows redirects), failures as `isError` results (an upstream answer over the 16 MiB read limit says that narrower options don't help, not the result cap's `SIZE_HINT`). |
| `src/mcp/result.ts` | `cleanStrings` (control, bidi, zero-width, tag and other invisible characters dropped in values and keys, an emoji's joiners kept), `fitResult` (answers fitted under `--max-result-chars`: the page's entries dropped first, then long texts cut further, then other lists' entries, which `reason` names; `nextOffset` only for a page that lost entries; a list keeps its first entry, `notes` stay whole, and so do the lists or objects a tool names in `keepWhole` (a snapshot or a dictionary, of which a part would be wrong data; not the page); a tool error when that is not enough, naming the kept ones). |
| `src/mcp/limiter.ts` | One per process around the upstream transport: 2 in flight, 120 a minute, a pause of at most 30 s on 429 for the origin that sent it, a bounded queue; a request they would hold past its deadline refused at once. |
| `src/mcp/http.ts` | node:http adapter for the SDK's `createMcpHandler`: POST /mcp, /healthz, Host and Origin checks (the SDK does neither) and CORS for an allowed origin, 1 MiB body, 8 requests at once, timeouts. |
| `src/mcp/stdio.ts` | stdio that answers the requests it has read when stdin ends, and a line that isn't JSON-RPC with an error (-32700, -32600) and a WARN record. |
| `src/mcp/config.ts`, `run.ts`, `index.ts` | Options (`node:util` parseArgs), argv -> exit code, the bin (console into log records, SIGINT/SIGTERM, stdin's end). |
| `src/mcp/credentials.ts`, `auth.ts` | The credentials hook (api.ts's `findCredentials`; this API needs none) and the secrets redacted from results and records (`Secrets`: a value under 16 characters only as a whole occurrence, not inside a run of letters and digits of any script; a longer one, a token, wherever it stands); the HTTP bearer token of `--auth-token-file` (read once at start: no link, owned by the server's user, mode 600, one token of at least 32 characters, a regular file opened non-blocking, so a FIFO is refused at once instead of blocking the start). |

The protocol is the SDK's: `@modelcontextprotocol/server` 2.5.0, bundled with its core, zod and `@opentelemetry/api` (telemetry stays off)
(prepack). It serves the 2026-07-28 revision and the 2025 handshake (2025-11-25, 2025-06-18)
statelessly, on stdio (`serveStdio`) and HTTP. The SDK bundles AJV 8.18 into its own code to
validate tool arguments against the input schemas; an SBOM doesn't list that copy.

Accepted SDK behaviour on stdio: a client that sends `notifications/initialized` and a request
before the answer to its `initialize` (the MCP lifecycle says it must wait) gets its answers
late, at the next event on the connection, because `serveStdio` decides the protocol era from
the opening exchange. Real clients wait (the official one: three concurrent calls in ~10 ms), so
nothing is worked around here.

**The kit.** Everything in `apps/mcp` but `tools.ts`, `api.ts`, `test/helpers.ts`,
`test/tools.test.ts` and the conformance tests' adapter blocks, plus `packages/log`,
`apps/cli/src/cli/limits.ts`, `tools/image/` (but `smoke.json`), `tools/interop/` (but
`interop.json`), `tools/bump.mjs`, `tools/pack/` and the workflows `ci.yml`, `images.yml`,
`release.yml` and `publish.yml`, is the kit of `create-cli-template` (in the api-cli workspace),
the same in every repository with an MCP server: a fix lands there first and comes here with
`npm run sync-kit -- ../pegel-online-cli` (run in create-cli-template; `--check` lists the
drift).

Tests (`apps/mcp/test`) run in-process over the SDK's InMemoryTransport with raw JSON-RPC (the
kit's `harness.ts`). The rules every server follows are the shared conformance tests
`conformance-m1-…` to `conformance-m12-…` (protocol and tool rules, HTTP, Host and Origin,
stdio with the built bin, config, limiter, result shaping, drain, call errors, MCP.md,
credentials, the HTTP bearer token of `--auth-token-file`: `auth.ts`, required where `api.ts`
exports `HTTP_NEEDS_AUTH_TOKEN = true`, for an API called with a personal account), each with an
adapter block naming this repo's calls and mock answers (this API needs no credentials, so the
credentials tests are skipped); `tools.test.ts` holds this server's
own (the eight tools, the traps; the mock API and the recorded answers are the client's `test/fixtures.ts`, the readings timed against the clock the tests pass). The stdio tests start the built bin (30 s each). `tools/interop/` checks the built server against the official
client 2.5.0 (stdio and HTTP; legacy, auto and pinned 2026-07-28) in ci.yml's `interop` job;
it has its own lockfile and is never installed by the workspace, release or publish runs; the
calls it makes and the mock's answers are in `tools/interop/interop.json`.

## Container image

`tools/image/` builds both apps' images (Dockerfile targets `cli` and `mcp`) from their release
tarballs (`npm pack` output), never from source: `ADD` unpacks it onto distroless Node 24 (Debian 13, `nonroot`, uid 65532), so the image
holds exactly the files npm users get. The base, BuildKit, the test registry, skopeo (local runs
only), syft and grype are pinned in `pins.json`; bump them in the deps round. A Node or Debian
security fix reaches the image only through a new base digest, so it means a patch release.

| Script | What it does |
|---|---|
| `build.mjs` | Multi-arch OCI archive (amd64, arm64), reproducible: no provenance or SBOM attestation, timestamps from `SOURCE_DATE_EPOCH` (default: the HEAD commit's time). Two builds give the same index digest; compare index digests, not files. |
| `push.mjs` | Copies the archive to a registry with skopeo (`--all --preserve-digests`) and checks the digest the registry serves. Used for the local test registry and for ghcr.io. |
| `smoke.mjs` | First checks the image as it ships: its configured user, and the process's uid and gid without `--user`, must be 65532 (the Dockerfile's own `USER 65532:65532`, which holds even on a base without that user). Then runs it read-only, without capabilities, as an arbitrary uid: `--version`, `--help`, a network error, one request to a mock upstream (`smoke.json`), and `docker stop`, which must end a waiting call with 143 in under 5 s. |
| `sbom.mjs` | One CycloneDX SBOM per platform with syft, and with `--gate true` grype over them: a fixable high or critical finding fails. Accepted findings go into `.grype.yaml` with a reason. CI only. |

Locally (colima; the scripts never read your docker config, so no credential helper is asked):

```bash
export DOCKER_HOST=unix://$HOME/.colima/default/docker.sock
npm pack --workspace apps/cli --pack-destination dist-artifacts
node tools/image/build.mjs --app cli --tarball dist-artifacts/<tarball>.tgz --out dist-artifacts/cli.oci.tar
docker run -d -p 127.0.0.1:5055:5000 <registry pin from pins.json>
node tools/image/push.mjs --archive dist-artifacts/cli.oci.tar --to 127.0.0.1:5055/pegel-online-cli:dev
node tools/image/smoke.mjs --app cli --image 127.0.0.1:5055/pegel-online-cli@<index digest>
```

In CI: `images.yml` does all of it on every push and weekly, with the arm64 image smoke-tested on
an arm64 runner and the vulnerability gate. In `release.yml` the job `image` builds from the
checked tarball and records the archive's digest, `image-sbom` makes the SBOMs (no gate: the
scanner's database changes daily), `attest` signs build provenance for the tarball, the archive
and the image index, and the release attaches the archive, the image SBOMs and `SHA256SUMS`.
`publish.yml` publishes the release's own files: both tarballs to npm and both archives to
`ghcr.io/maschinenlesbar-org/pegel-online-cli` and `…/pegel-online-mcp` (with the run's `GITHUB_TOKEN`), each checked
first against the immutable release (`gh release verify-asset`) and the provenance `release.yml`
signed for that tag (`gh attestation verify`).
`apps/cli/test/conformance-p32-image-pipeline.test.ts` (shared) pins these rules.

As PID 1 the bin shim listens for SIGINT, SIGTERM and SIGHUP (`exitOnSignalsAsPid1`): without
a listener the kernel drops them, and `docker stop` would wait 10 s and kill.

## Website

The project website — <https://maschinenlesbar.org/pegel-online-cli/> in English and
<https://maschinenlesbar.org/pegel-online-cli/de/> in German — is built from `site/`
with [Jekyll](https://jekyllrb.com/), [banira](https://sebs.github.io/banira/) web components
and [Fylgja](https://fylgja.dev/) CSS, and deployed by `docs.yml` together with the TypeDoc API
reference under `/api/`. Its content comes from this repository: the README intro and quick
start, the command tree of the built CLI (`site/scripts/cli-reference.mjs`), `Usage.md`,
`GLOSSARY.md` and its German version `GLOSSARY.de.md`, the skills, and the skill examples in
`EXAMPLE.md` and `EXAMPLE.de.md`. The only repo-specific files are `site/_config.yml` (which
also says where the published manifest and the built program are: `manifest:
apps/cli/package.json`, `program: apps/cli/dist/src/cli/program.js`) and
`site/_data/project.yml` (the German intro and the access requirements); the rest of `site/` is
identical in every maschinenlesbar.org CLI. Its originals are in `kit/` of the organisation
website's repository (`maschinenlesbar-org.github.io`): change them there and copy them into
every CLI with `node kit/sync.mjs`. `site/kit.json` holds the kit's version and the
checksums; the site build stops if a shared file was edited here. When the README intro
changes, update the German intro in `site/_data/project.yml`.

The build also writes `sitemap.xml`: every page in both languages, and `/api/`. Crawlers
find it through `robots.txt` at the root of maschinenlesbar.org, which only the
organisation website can serve; its `site/_data/sites.yml` lists every site's sitemap, so a
new CLI gets a line there.

Every page carries a description and Open Graph tags for link previews, and the home
pages schema.org JSON-LD (`SoftwareApplication`); the preview image and the icons are the
organisation website's. `site/404.html` is this site's not-found page, in both languages.

```bash
npm run build                        # the CLI, for the command reference
cd site && npm ci && bundle install  # once (Node >= 22.12, Ruby 3.4, Bundler)
npm run serve                        # http://127.0.0.1:4000/pegel-online-cli/
```

## License

Licensed under **[AGPL-3.0-or-later](LICENSE)** — see
**[LICENSING.md](LICENSING.md)**. This project does **not** accept external code
contributions; see **[CONTRIBUTING.md](CONTRIBUTING.md)**.

## The log on stderr

Every diagnostic line on stderr is a log record (`apps/cli/src/cli/log.ts`): a timestamp, a level
(`ERROR`, `WARN`, `INFO`) and a topic, `pegel.<area>`. `--log-format text` (the default)
writes it log4j style, `<ISO 8601 UTC> <LEVEL padded to 5> [<topic>] <message>`;
`--log-format jsonl` writes one JSON object per line with exactly `ts`, `level`, `topic`
and `msg`. A record is always one line: `formatLogRecord` runs `escapeForRecord` over
the message (text) or the whole JSON object (jsonl), which writes CR and LF as `\r`/`\n`,
every other C0 control but TAB, DEL and C1 as `\u00XX`, and U+2028, U+2029 and the bidi
controls as `\uXXXX`, so no text that reaches a record, by whatever path, can split it,
forge another one or steer the terminal. Before that a lone surrogate (half a
character, which jq rejects, stopping the whole stream) becomes U+FFFD (`toWellFormed`,
exported from `errors.ts`), and a message longer than `MAX_RECORD_MESSAGE` (4000
characters, exported) is cut at a code point and ends in `… (N more characters)`. The areas are `cli` (usage errors, commander's messages, validation errors such
as an ambiguous station name, unexpected errors),
`api` (the API's answers: an error status, a malformed answer — a `PegelParseError`: bad
JSON, an unknown charset, a 2xx body without the documented shape — and the notes on a
filter that matched nothing or a name two stations share, and text replaced with U+FFFD, a
WARN), `http` (the
connection, the cleartext warning) and `output` (an answer nested too deeply or too large to
print, a failed write to stdout). A failed
write to stdout other than a closed pipe (`handleOutputErrors`, in the bin shim, outside
`run()`) is an ERROR record of `pegel.output` (`Could not write to stdout: …`) — also a write
cut short when stdout is a regular file (`> out.json` under a file-size limit or on a full disk:
EFBIG, ENOSPC), which `stdoutWriter` (`io.ts`) writes with `writeAll` and reports as stdout's
`error`, where Node's stream ignored the short count and exited 0 —, in the
format argv asks for and redacted like the run's log (`processLogger`). So are Node's own
process warnings (`installWarningLog`, also installed by the shim): a WARN record of
`pegel.cli`, `(node) <name>: <message>`, instead of Node's plain `(node:PID) Warning: …`
line (e.g. with `NODE_TLS_REJECT_UNAUTHORIZED=0`). Code logs through `logOf(deps)` and never writes
diagnostics with `io.err` directly. `run()` builds the logger from argv before commander
parses it (`logFormatFromArgv`, used only for the records of a parse error: it takes the
first `--log-format`, as commander does with `once()`, and skips the value of the
program's own value options, as commander does; a `preAction` hook then sets the format
commander parsed, so `--user-agent --log-format=jsonl` logs text), so commander's own
usage errors are records too: its `error: …` an ERROR of
`cli` (a `(Did you mean …?)` line joined to it), and the help it shows after one an INFO
record per line (`writeCommanderErr`). A command group without its subcommand
(`pegel stations`) and global options without a command log an ERROR "missing command:
`pegel stations <subcommand>`" first, then the help as INFO records per line, and exit 2.
`run.ts` replaces commander's built-in `help [command]` with its own `help [command...]`
(`addHelpCommand`, in `configureTree`, so the tree the website documents is unchanged): it
walks every name, and an unknown one is reported like `pegel nope` (`error: unknown command
'nope'`, exit 2). A bare `pegel` stays the discovery request: help on stdout, exit 0. The log is built
with the run's redaction
(`withRedactedOutput`), which replaces a secret in the message only, before it is
escaped: the frame is never touched, and a secret is kept out of the log in either format. `CliDeps.now` makes the
timestamps testable. stdout carries data only, and a record waits for it: the default
`io.err` (`stderrAfterStdout`) holds a record while stdout still has data queued and
writes it, in order, once that is out, so with `2>&1 |` and a slow reader a record never
lands inside the JSON. Conformance test P23
checks all of this, and its body is shared across the *-cli repos.
