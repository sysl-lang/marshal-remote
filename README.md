# marshal-remote

marshal's jobs on a phone. An Android app written in [sysl](https://github.com/sysl-lang/sysl) on
[Skitter](https://github.com/sysl-lang/skitter). It finds your Mac on the local network, lists the
jobs marshal is running, queueing and has finished, and follows a job's log as it grows.

**It only reads.** marshal's remote API has no endpoint that kills or starts a job, and this app
never will.

## On the Mac: turn on marshal's remote API

The remote API arrives in **marshal 0.4.3** and is **off by default**. Turn it on in marshal's
config:

```
remote.enabled = true
remote.port = 7177
```

`remote.port` defaults to 7177. When the listener first starts, marshal makes a token and keeps it
in `~/.marshal/remote-token`, mode 0600. To print it:

```
marshal remote token
```

To replace it (every phone then has to be given the new one):

```
marshal remote rotate
```

While the listener is up, marshal announces itself over Bonjour as `_marshal._tcp`, under the Mac's
computer name.

## On the phone: pairing by token

The first screen lists every Mac announcing `_marshal._tcp` on this network. Paste the token from
`marshal remote token` into the token field, then tap the Mac. Where the network blocks multicast,
type `host:port` into the address field instead (`192.168.1.20:7177`, or `192.168.1.20` for the
default port).

The token is kept from then on, and so is a typed address. If marshal refuses the token (after
`marshal remote rotate`, or because it was mistyped), the app forgets it and asks again.

| screen | what it shows |
|---|---|
| Macs | the Macs found, a typed address, the token |
| Jobs | marshal's list: label, state, elapsed time, exit code, refreshed every 3 s. marshal's own word is shown beside the state where it has one: `queued (held)`, `killed (lost)`, `killed (dependency failed)`. The line above the list shows the Mac's name, units in use, and the running and queued counts |
| Job | one job and its log, followed by polling until marshal says the log is done. **follow** shows the last 60 lines |

## Plain HTTP on the LAN

**The token and the job list cross the network as plain HTTP.** Anyone on the same Wi-Fi can read
them, the token included. That is accepted for v1 because the API only reads: someone holding the
token can see your jobs, labels, directories and logs, but cannot change anything. Don't turn the
listener on over a network you don't trust. TLS is planned for v2.

## The contract: marshal remote API v1

Every request carries `Authorization: Bearer <token>`. A missing or wrong token is answered with 401
and `{"error":"unauthorized"}`. The bodies are JSON, UTF-8.

| request | answer |
|---|---|
| `GET /v1/status` | marshal's version, the Mac's name, units and memory in use and in total, the counts of running and queued jobs |
| `GET /v1/jobs` | `{"jobs":[…]}`: running and queued, then the last 50 finished, newest first |
| `GET /v1/jobs/{id}` | one job, or 404 `{"error":"no such job"}` |
| `GET /v1/jobs/{id}/log?from=N&max=M` | `{"from","next","done","text"}`: the log's bytes from `N`, at most `M` (65536 by default) |

A job has an `id`, `label`, `kind`, `dir`, `state` (`queued`, `running`, `exited`, `killed` or
`timeout`), `detail` (marshal's own word for the state), `landing`, `units` (which may be
fractional), `mem_bytes`, `submitted`/`started`/`ended` times, `elapsed_s`, `deadline_s` and `exit`.
A field marshal does not track is `null`, never left out.

The log offsets are bytes of the raw log; `text` has any invalid UTF-8 replaced by U+FFFD. The phone
asks again from `next` until `done` is true:
- at once after a full page;
- after 1 s when something arrived;
- after 2.5 s when nothing did.

**How the app reads it:**
- A `null` field, or one left out, is shown as a dash; a job with no label is shown by its number.
- A state v1 does not name is shown as marshal wrote it.
- A value of the wrong type is reported as an error, not shown as a made-up number.

## Building and installing

```
export ANDROID_HOME=~/Library/Android/sdk
./fetch-sdl3.sh
JAVA_HOME=<a jdk 17-25> ./gradlew assembleDebug
adb install -r app/build/outputs/apk/debug/app-debug.apk
```

It needs sysl 0.13 or newer and an **arm64** phone or emulator. `fetch-sdl3.sh` downloads SDL3's
Android release into `app/libs/`, which is not committed.

**Two things only a real phone on Wi-Fi shows.** On an emulator, the Mac is `10.0.2.2` and the
emulator's network carries no multicast from it. So discovery finds nothing there: type
`10.0.2.2:7177`. The app has been run on an arm64 emulator against a server speaking the contract:
- the list, the status line and a followed log all worked;
- the discovery permission prompt came up;
- browsing started without a JNI error.

**Finding a Mac over real Wi-Fi has not yet been checked on hardware.** Some networks block
multicast between clients, and on those only the typed address works.

To check that the shipped library carries the JNI bridge, look for the entry point and Skitter's five
JNI methods in it:

```
unzip -o -q app/build/outputs/apk/debug/app-debug.apk 'lib/arm64-v8a/libmain.so' -d /tmp/mr
nm -D --defined-only /tmp/mr/lib/arm64-v8a/libmain.so | grep -E 'SDL_main|Java_sh_sysl_skitter'
```

## How it is put together

```
program/main.sysl            the three screens, and the loop that polls
program/remote/endpoint.sysl a typed host:port
program/remote/token.sysl    the token: read, kept, forgotten
program/remote/api.sysl      the v1 JSON shapes, decoded
program/remote/tail.sysl     the log-offset arithmetic
program/remote/http.sysl     one GET: sysl.net's socket, llhttp's response parser
program/remote/reply.sysl    200 / 401 / 404 / anything else
program/remote/exchange.sysl one request on a thread of its own, polled once a frame
```

- **Discovery is Skitter's** (`sh.sysl.skitter.discover`, from skitter 0.4.0).
  - `NsdManager` browses in the activity and holds a multicast lock while it does.
  - It needs `skitter.permissions=discovery` in `gradle.properties`.
- **HTTP is the standard library's `sysl.net` plus [llhttp](https://github.com/sysl-lang/llhttp).**
  - One blocking connection per request, with a 5 s timeout each way.
  - Each request runs on a thread of its own, so the frame loop never waits.
  - llhttp reads the response, so `Content-Length`, chunked and close-delimited bodies all work.
- **JSON is the standard library's `sysl.encoding.json`.**

## Tests

```
cd program
sysl test .
```

There are 78, and they run on the Mac. They cover:
- every contract shape: nulls, an unknown state, fractional units, `detail`, invalid UTF-8, an empty list;
- typed addresses;
- the token, and the 401;
- the log-offset arithmetic.

`remote/fixture_tests.sysl` is a fixture marshal: a loopback server that speaks the v1 contract and
sends its log answers chunked. The HTTP client and the threaded exchange are tested end to end
against it, including:
- a 404;
- a response cut short;
- a response that is not HTTP;
- nothing listening;
- a log followed five bytes at a time to its end.

## Licence

ISC.
