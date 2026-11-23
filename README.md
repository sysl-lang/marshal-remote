# marshal-remote

marshal's jobs on a phone, read-only. An Android app written in [sysl](https://github.com/sysl-lang/sysl)
on [Skitter](https://github.com/sysl-lang/skitter). It finds the Mac on the local network, lists the
jobs marshal is running, queueing and has finished, and follows a job's log as it grows.

**It only reads.** v1 of marshal's remote API has no way to kill or start anything, and this app
never will.

## Using it

On the Mac, turn marshal's listener on (`remote.enabled = true` in marshal's config; the port is
`remote.port`, 7177 by default) and print the token:

```
marshal remote token
```

On the phone, the first screen lists every Mac announcing `_marshal._tcp` on this network. Paste
the token, then tap the Mac. Where the network blocks multicast, type `host:port` instead. The token
is kept from then on. If marshal refuses it (after `marshal remote rotate`, say), the app forgets it
and asks again.

| screen | what it shows |
|---|---|
| Macs | the Macs found, a typed address, the token |
| Jobs | marshal's list: label, state (with marshal's own word beside it: `queued (held)`, `killed (lost)`), elapsed time, exit code. It is refreshed every 3 s. The status line above it shows units in use and running/queued counts |
| Job | one job and its log, polled with `from=next` until marshal says it is done. **follow** shows the last 60 lines |

**Plain HTTP.** Anyone on the same Wi-Fi can read the token and the job list. v1 accepts this
because it only reads; TLS is planned for v2.

## Building it

```
export ANDROID_HOME=~/Library/Android/sdk
./fetch-sdl3.sh
JAVA_HOME=<a jdk 17-25> ./gradlew assembleDebug
adb install -r app/build/outputs/apk/debug/app-debug.apk
```

It needs sysl 0.13 or newer. An emulator works, and it must be **arm64**. On an emulator, the Mac
is the host at `10.0.2.2`, and multicast does not reach it, so type `10.0.2.2:7177`.

To check that the shipped library carries the bridge, look for the entry point and the four JNI
methods in it:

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

- **Discovery is Skitter's** (`sh.sysl.skitter.discover`). `NsdManager` browses in the activity
  and holds a multicast lock while it does. It needs `skitter.permissions=discovery`.
- **HTTP is the standard library's `sysl.net` and [llhttp](https://github.com/sysl-lang/llhttp).**
  It makes one blocking connection per request, with a 5 s timeout each way, on a thread of its own,
  so the frame loop never waits. llhttp reads the response, so `Content-Length`, chunked, and
  close-delimited bodies all arrive the same way.
- **JSON is the standard library's `sysl.encoding.json`.** Bodies are read as UTF-8, with any
  ill-formed byte replaced first. A `null` field, or one left out, is `None`. A state v1 does not
  name is kept and shown as it was written.

## Tests

```
cd program
sysl test .
```

These run on the Mac. They cover every contract shape, including the nulls, an unknown state,
fractional units, `detail`, invalid UTF-8, and an empty list. They also cover typed addresses,
the token and its 401, and the log-offset arithmetic. `remote/fixture_tests.sysl` is a fixture
marshal: a loopback server that speaks the v1 contract and sends the log answers chunked. The HTTP
client and the threaded exchange are tested end to end against it.

## Licence

ISC.
