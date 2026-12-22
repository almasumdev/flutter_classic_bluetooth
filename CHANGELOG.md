## 1.7.8

### Fixed

- **`input` never ended when the device dropped the link on Windows, Linux,
  macOS and iOS.** Only the connection state changed, so code waiting for
  `onDone` waited forever. `input` now completes on every platform, and a
  `sendAndReceive()` still waiting for its reply fails at once with a
  `BtcConnectionException` instead of running out its timeout.
- **Some lost connections were not reported on Android.** If the input stream
  could not be opened, or the link dropped before the app started listening,
  the connection still looked connected. Both now report `disconnected`.
- **Closing a connection after the device went away threw an error on
  Android.** `close()` and `finish()` now complete normally.

## 1.7.7

### Fixed

- **Listening to a connection's input again started another reader on
  Android.** Each new listen, including every `sendAndReceive()` call, added a
  thread reading the same socket. Incoming bytes were split between those
  threads, so a reply could arrive in the wrong order, and the threads stayed
  until the link closed. The socket is now read by one thread for the life of
  the connection, and a listener that subscribes after the link has dropped
  gets a done event straight away.

## 1.7.6

### Fixed

- **The Linux build failed on compilers that default to C++14.** The plugin
  uses C++17 but only took the language level from the app, and Flutter's
  Linux template asks for C++14. On Debian 12 or Ubuntu 22.04 with clang 14,
  every app using the plugin then failed to build. The plugin now asks for
  C++17 on its own target, and the app's settings are unchanged. Thanks to
  @SensorSimpl for the report and the fix.

## 1.7.5

### Fixed

- **Starting discovery a second time crashed the app on macOS.** The old
  device inquiry keeps an unretained pointer to its delegate and uses it when
  it is freed, but the delegate was released first. The previous inquiry is
  now stopped and detached before either is released, so a second scan works,
  and a late completion from the old scan can no longer end the new one.
  Thanks to @ahmeddhus for the fix.

## 1.7.4

### Fixed

- **Some paired SPP printers never connected on Windows.** `connect()` asked
  Winsock to resolve the service UUID itself, and with some devices that
  lookup fails with `WSAEADDRNOTAVAIL` (10049) even though the device is
  paired and its serial service works: Windows had created a COM port for it,
  and a socket opened on RFCOMM channel 1 printed. On that error only,
  `connect()` now retries on the channel an SDP query reports and, for SPP,
  on channel 1. Other failures end as before. The `connectionFailed` message
  now carries the WSA error codes, and its details add `wsaError`.

## 1.7.3

### Fixed

- **One failed write broke the connection's output for good.** Every later
  write failed with the same error without being sent, and `finish()` threw
  before disconnecting, which left the native link open. A failed write now
  reports its error only to its own caller, later writes still go out, and
  `finish()` and `close()` always disconnect.

## 1.7.2

### Fixed

- **A burst of small length-prefixed frames slowed down with the square of its
  size.** `BtcLengthFrameSplitter` and `lengthFrames()` removed each frame from
  the front of the buffer as they read it, which moved every remaining byte. A
  single read holding 40,000 two-byte frames took about 3400 ms and 80,000 took
  about 17 seconds. Frames are now read by position and the consumed bytes
  dropped once, so the cost grows in a straight line. Frames, their order and
  the error on a bad length are unchanged.

## 1.7.1

### Fixed

- **Splitting a long frame slowed down with the square of its length.**
  `frames()`, `lines()` and `BtcFrameSplitter` searched the whole buffer for
  the delimiter again on every incoming chunk, and an RFCOMM link delivers a
  long frame a few bytes at a time. A 128 KB frame in 20-byte chunks took about
  340 ms; it now takes about 20 ms, and the cost grows in a straight line. The
  search resumes where the previous chunk stopped, backing up just far enough
  for a multi-byte delimiter that straddles two chunks.
- **An empty delimiter never split anything**, so the buffer grew for the life
  of the connection. It is now rejected with an `ArgumentError` when the
  stream is bound.

## 1.7.0

A write can wait for a reconnect instead of being refused.

### New

- **`BtcReconnectingConnection.waitConnected({timeout})`**. `send` throws while
  a reconnect is in flight, so sending anything during a drop meant watching
  `state` and queueing the write yourself. Await this first and the write goes
  out as soon as the link is back:

  ```dart
  await link.waitConnected(timeout: const Duration(seconds: 10));
  await link.sendLine('STATUS?');
  ```

  It returns straight away when already connected, and throws if the link is
  closed, has given up after exhausting `maxAttempts`, reaches either of those
  while waiting, or the timeout runs out first. Without a timeout it waits as
  long as the reconnects keep going.

## 1.6.0

Connecting on iOS no longer needs the call to be written differently.

### Fixed

- **`connect()` failed on iOS whenever the `uuid` was an RFCOMM service UUID.**
  On iOS that argument is the accessory's MFi protocol string, so the default
  `BtcUuid.spp`, which is right on Android, could never match and the attempt
  failed with "No MFi accessory found with protocol". The plugin now resolves
  it: when the addressed accessory advertises exactly one protocol, that one is
  used, so the same call runs on both platforms. Thanks to @xbeaufils for the
  report.
- When an accessory advertises several protocols the attempt still fails, but
  it now names them and reports `BtcConnectFailure.serviceNotSupported` rather
  than `unknown`. Choosing one silently could open the wrong service.
- The "no accessory found" message now lists the protocols that are actually
  available, or says that nothing is connected and points at the `Info.plist`
  entry, instead of only repeating what was asked for.

### Docs

- `connect`'s dartdoc, the README FAQ and the troubleshooting page explain what
  the `uuid` means on iOS and where to find an accessory's protocol strings.

## 1.5.0

Framing for binary protocols, where a delimiter cannot work.

### New

- **`BtcLengthFrameSplitter`** and the matching `input.lengthFrames()` stream
  extension, for a protocol whose messages each begin with their own length.
  A delimiter cannot frame binary data, because a payload byte is free to take
  the delimiter's value; this reads the count instead.
- A `prefixLength` of 1, 2 or 4 bytes, `bigEndian` for the byte order, and
  `lengthIncludesPrefix` for protocols whose number counts its own header.
  `maxFrameLength` rejects an implausible length rather than reserving memory
  for it.
- `frame()` on the same object writes an outgoing payload with the matching
  prefix, so replies go back in the shape the device expects.

### Notes

A partial frame is never emitted: the transformer waits for the whole payload,
reassembling across chunk boundaries, down to one byte at a time. The tests
cover that case, a payload made entirely of newline bytes, a prefix split
across two reads, and a frame-then-split round trip.

This is pure Dart, so unlike the connection paths it is fully covered by the
test suite rather than only compiled.

## 1.4.1

An empty `getPairedDevices()` on iOS now says why, instead of saying nothing.

### Fixed

- **`getPairedDevices()` on iOS could return an empty list with no clue why.**
  iOS filters the list silently: it hides accessories that are not MFi, whose
  protocol string the app has not declared, or that are paired but not
  connected. When the list comes back empty and `Info.plist` declares no
  `UISupportedExternalAccessoryProtocols` at all, the plugin now logs a warning
  to the console saying so and pointing at the fix. It logs once per launch and
  does not change what the call returns. Thanks to @xbeaufils for the report.

### Docs

- The README FAQ and the troubleshooting page on the docs site now walk through
  all three reasons iOS returns an empty list, including the one no plugin can
  change: a device that is not MFi certified is never visible on iOS.

## 1.4.0

Migrates to built-in Kotlin, so the plugin builds under AGP 9.

### Fixed

- **The plugin applied the Kotlin Gradle Plugin itself**, which AGP 9 refuses.
  Apps on AGP 9 saw "Your app uses the following plugins that apply Kotlin
  Gradle Plugin (KGP): flutter_classic_bluetooth", and with built-in Kotlin
  turned on the build failed outright rather than warning. `id("kotlin-android")`
  is gone from the plugin's `plugins` block, the `kotlinOptions` block is gone
  from `android {}`, and the JVM target now comes from a top-level
  `kotlin { compilerOptions { jvmTarget = JvmTarget.JVM_17 } }`. Thanks to
  @xbeaufils for the report.
- The plugin's `android/settings.gradle.kts` held Groovy syntax, which is not
  valid Kotlin, and sat next to a duplicate `android/settings.gradle`. There is
  now one settings file and it parses.

### Changed

- **Minimum SDK is now Flutter 3.44 / Dart 3.12.** `kotlin.compilerOptions`
  needs KGP 2.0, and Flutter only guarantees that from 3.44. Nothing in the Dart
  API changed, so if you are pinned below 3.44, staying on 1.3.0 costs you
  nothing but this build fix.
- The example app moves to AGP 9.0.1, Gradle 9.1.0 and Kotlin 2.3.20 with
  `android.builtInKotlin=true`, which is the configuration this release is
  validated against.
- The Dart 3.12 language version turns on lints the old constraint did not, so
  four constructors now take initializing formals and one test uses a
  null-aware element. Callers are unaffected: an initializing formal for a
  private field keeps its public name at the call site, so `methodChannel:` and
  `connector:` are still spelled the same way.

### Notes

Verified both ways round on a real build rather than by reading. With the old
build script, AGP 9.0.1 and built-in Kotlin fail the example build and name the
plugin's own `android/build.gradle.kts`; with this release it builds. The
previous setup, AGP 8.11.1 with built-in Kotlin off, still builds too, so the
change is not a one-way door for apps that have not moved to AGP 9 yet.

No behaviour changed in this release. Beyond the build files, the only Dart
edits are the lint cleanups listed above, which are signature-compatible, and a
reformat that the new language version asks for. No Kotlin, Swift or C++ source
changed at all.

## 1.3.0

Large and partial writes no longer lose data, and a write over 64 KB no longer
crashes on macOS.

### Fixed

- **macOS crashed on any write larger than 65535 bytes.** The length was passed
  as `UInt16(count)`, and that conversion traps in Swift rather than truncating,
  so the app went down. Writes are now chunked to the channel's own MTU and each
  chunk is length-checked before the conversion, so it cannot trap.
- **macOS reported a write as successful before the bytes were on the wire.**
  `writeAsync` returns once the write is queued, and its result was used as the
  outcome. Chunks are now written synchronously, in order, on a background
  queue, with the completion hopping back to the platform thread, so success
  means the data actually went and the platform thread is still not blocked.
- **Windows silently dropped the tail of a payload.** `send` may accept fewer
  bytes than it was given, and only `SOCKET_ERROR` was treated as failure, so a
  short send was reported as a complete write. It now loops until every byte is
  gone.
- **Linux and iOS reported failure after a partial write.** Both compared the
  accepted count against the payload length and returned false without sending
  the rest, leaving the peer mid-frame. Both now finish the write. Linux also
  retries on `EINTR`, which is an interruption rather than a failure.

These are native fixes. Android and Windows were built locally and every
platform is compiled in CI, but none of them has been exercised against real
hardware, so treat this release as worth testing against your own device before
you depend on it.

## 1.2.0

Retry a connection, but only when retrying can work.

### New

- `connectWithRetry` repeats a failed connect while the cause is transient and
  gives up immediately when it is not. A first connect to a Classic device
  fails often and for reasons that need opposite handling: a device asleep or
  briefly out of range usually answers on the second attempt, while one that was
  never paired will refuse forever. Retrying blindly makes that second case
  slower without making it work, and delays the message the user needs.
- `unreachable`, `busy` and `timeout` are retried with backoff doubling from
  `initialBackoff`. `notPaired`, `adapterOff`, `permissionDenied` and
  `serviceNotSupported` throw on the first attempt.
- `maxAttempts` counts the first try, so the default of 3 allows two retries.
  The exception from the final attempt propagates, so the caller still sees a
  real cause rather than a summary. `timeout` applies per attempt.

The connect fallback ladder itself is still not in this release. It changes the
path a working connection takes, and validating that needs real hardware.

## 1.1.0

Say why a connection failed.

### New

- `BtcConnectionException.cause` reports why `connect()` failed, as a
  `BtcConnectFailure`: `adapterOff`, `notPaired`, `permissionDenied`,
  `unreachable`, `serviceNotSupported`, `busy`, `timeout` or `unknown`. A bare
  "connection failed" is the most reported complaint against Bluetooth Classic
  plugins, because the caller cannot tell a device that is switched off from one
  that was never paired from a refused permission.
- `BtcConnectFailure.description` is a short sentence safe to show a user, and
  `isRetryable` marks the three transient causes so retry logic does not have to
  hard-code the list.
- `toString()` now names the cause, so a bare log line is useful on its own.

Android classifies the failure. It reports nearly everything as a plain
IOException, so the adapter and bond state are checked before the message is
consulted. Classification runs only on the failure path, so it cannot affect a
successful connect. The other platforms report `unknown` until they classify
too; treat `unknown` as "no information", not as "no cause".

## 1.0.1

Stop shipping an uncapped location permission into every app, and stop
discovery crashing or inventing a signal strength on some devices.

### Fixed

- **The plugin's own manifest put an unbounded `ACCESS_COARSE_LOCATION` into
  every app that depends on it.** Only the plugin declared that permission, so
  it reached the merged manifest exactly as written, uncapped, even in apps that
  had carefully scoped their own location permissions to `maxSdkVersion="30"`.
  An app targeting Android 12 or later was therefore requesting coarse location
  on every API level and having to answer for it in a Play data safety review.
  Both location permissions now stop at API 30 in the plugin manifest, and
  `BLUETOOTH_SCAN` carries `neverForLocation`, which is accurate for Bluetooth
  Classic serial and lets an app drop location entirely on Android 12 and above.
- **Discovery reported a missing signal strength as -32768.** `EXTRA_RSSI` is
  not present on every device, and reading it with a sentinel default passed
  that sentinel through as a real reading. `BtcDevice.rssi` is documented as
  nullable and is now actually null when the platform did not report one.
- **Discovery could take the app down on Android 12 and above.** Reading a
  device's type, name, bond state, alias or UUIDs needs `BLUETOOTH_CONNECT`, and
  a permission revoked between a scan starting and a result arriving threw
  inside a broadcast receiver, where nothing could catch it. Those reads are now
  guarded, and a device is reported with whatever detail is available rather
  than crashing or being silently dropped.

### Changed

- Android setup is now nothing to add. The permissions ship in the plugin
  manifest already scoped correctly, so an app no longer has to copy a block
  into its own manifest to get the right result. Declaring them yourself still
  works and still wins.

## 1.0.0

First stable release. The API is settled, and anything breaking waits for 2.0.0.

### New

- **Permission API.** `checkPermissions()` reports the current status without
  prompting, `requestPermissions()` asks for what the platform requires, and
  `openAppSettings()` opens this app's settings page. `BtcPermissionStatus` has
  four values: `granted`, `denied`, `permanentlyDenied`, and `notRequired`.
- **Per-operation permissions.** Both calls take a `permissions` set of
  `BtcPermission.scan`, `.connect` and `.advertise`, defaulting to scan plus
  connect. Android 12 split one Bluetooth permission into three, so an app that
  only talks to a device the user already paired can now ask for `connect`
  alone instead of a prompt covering scanning it never does.
- Internally, every method now asks for only the permission it needs.
  `startDiscovery` asks for scan, `connect` and `getPairedDevices` and the
  server ask for connect, and `setDiscoverable` asks for advertise. Before
  this, any of them demanded scan and connect together.
- **The Android location trap.** `isLocationServiceRequired()`,
  `isLocationServiceEnabled()` and `openLocationSettings()`. On Android 11 and
  below, discovery needs the system location toggle switched on as well as the
  permission. With the permission held and the toggle off, `startDiscovery`
  succeeds, reports no error, and never finds a device. There was previously no
  way to tell that apart from a genuinely empty room.
- Permissions were already requested implicitly, and still are, so no existing
  code has to change. What was missing was any way to ask on your own terms: to
  show a reason before the system dialog, to ask during onboarding rather than
  at the first scan, or to tell a recoverable refusal from a permanent one.

### Per-platform behaviour

- **Android 12 and above:** one grant per permission, reported together.
- **Android 7 to 11:** only scanning is gated, and by location rather than
  Bluetooth. Fine location from API 29, coarse below that. Connecting and
  advertising were granted at install time, so asking for them correctly
  reports `granted`.
- **iOS:** one Bluetooth grant covers all three scopes, read from
  `CBManager.authorization`. It governs CoreBluetooth, which this plugin uses
  only for adapter state, so a refusal shows up as
  `BtcAdapterState.unauthorized` while reaching an MFi accessory still works;
  that path is gated by the declared protocol strings instead.
- **Windows, macOS and Linux:** `notRequired`. Access is decided at build time
  by a manifest entry, an entitlement or the system's D-Bus policy.

`permanentlyDenied` is detected rather than guessed. Android's
`shouldShowRequestPermissionRationale` reads the same before the first prompt as
after a permanent refusal, so the plugin records per permission that it has
asked and uses that to tell the two apart.

### Changed

- `FlutterClassicBluetoothPlatform` gained six methods. They have default
  implementations, so a platform class that extends it keeps working. A class
  that implements it must add them; `plugin_platform_interface` asks
  implementers to extend for exactly this reason.
- CI now compiles the native code on all five platforms before a release is
  tagged. The Dart checks never touched it, so a Kotlin, Swift or C error could
  previously have reached pub.dev unbuilt.
- New documentation guide at
  https://flutter-classic-bluetooth.web.app/bluetooth-permissions.

## 0.1.10

Documentation and discoverability. No API or behaviour change.

### Changed

- Added a documentation website at https://flutter-classic-bluetooth.web.app,
  with task-based guides for permissions and platform setup, scanning,
  connecting, sending and receiving data, running an RFCOMM server, ESP32,
  HC-05 and Arduino, Bluetooth thermal printers, pairing, the desktop
  platforms, and troubleshooting. Linked from the package page via the
  `documentation` field, and from the README.

## 0.1.9

### Fixed
* `connect(timeout: ...)` no longer leaves a connection behind when the native
  attempt finishes after the deadline. A native connect cannot be cancelled, so
  one that succeeded late kept an open socket and two event channels that
  nothing in Dart could reach. Retrying in a loop left another one behind every
  time, until the adapter stopped accepting new connections. A late attempt is
  now closed and released for you.

### Changed
* Split the test suite into one file per area (plugin, method channel, models,
  connection, frame splitting, reconnect) sharing a single mock platform.
  Tests only; no change to the package.

## 0.1.8

### Changed
* New package logo.
* Tuned pub.dev topics and description for discoverability. No code changes.

## 0.1.7

### Fixed
* Windows: discovery result and state events are now delivered on the platform
  thread. They were being sent from the background discovery thread, which made
  Flutter warn about non-platform-thread channel messages and could drop events.
  Thanks to @translibrius for the report (#6).

## 0.1.6

### Changed
* Reworded the package description and swapped the `iot` topic for `printer` so
  developers searching pub.dev for thermal printer support can find the plugin.
  Metadata only; no API or behaviour changes.

## 0.1.5

### Added
* **Physical disconnect detection** (Android & iOS): when a connected device
  suddenly goes away (printer powered off, accessory unplugged, out of range),
  the plugin now detects it immediately, closes the dead connection, and emits
  `disconnected` on the connection's state stream so UIs and reconnect logic can
  react instead of the link appearing healthy. Android listens for
  `ACTION_ACL_DISCONNECTED`; iOS observes `EAAccessoryDidDisconnect`. Thanks to
  [@abbiyuarsyah](https://github.com/abbiyuarsyah).

### Fixed
* An ACL disconnect tears down the whole physical link, so all connections to
  the departed device are now closed, not just the first match (Android & iOS).
* iOS emits the terminal `disconnected` state exactly once, even when the stream
  delegate and the accessory-disconnect notification both fire for the same
  disconnect.
* iOS removes its `EAAccessoryDidDisconnect` observer on teardown.

## 0.1.4

### Fixed
* **iOS**: skip MAC-address and UUID format validation on iOS. The
  ExternalAccessory (MFi) framework hides the Bluetooth MAC address and exposes
  accessories by an opaque identifier, so the colon-separated MAC and standard
  UUID checks wrongly rejected valid iOS values. Validation still applies on all
  other platforms. Thanks to [@abbiyuarsyah](https://github.com/abbiyuarsyah).

## 0.1.3

### Added
* **Line / frame reading** for serial data: `Stream<Uint8List>.lines()` and
  `.frames()` extensions plus the `BtcFrameSplitter` transformer reassemble
  delimiter-terminated messages that span multiple `input` chunks. `.lines()`
  splits on `\n`, strips a trailing `\r`, and decodes to `String`, so ESP32 /
  HC-05 / Arduino serial output reads cleanly with `connection.input.lines()`.
  A `.decoded()` helper streams multi-byte-safe text.
* **Request/response**: `BtcConnection.sendAndReceive()` (and the same on
  `BtcReconnectingConnection`) writes a command and returns the first response
  line (or the first line matching a `where` predicate) with framing and a
  timeout handled for you. Ideal for AT-command devices.
* `BtcStreamSink.writeLine()` / `BtcReconnectingConnection.sendLine()`: write
  text with a trailing newline (CRLF by default).
* One-shot `FlutterClassicBluetooth.scan()`: starts discovery, collects results
  for a timeout (de-duplicated and merged), stops, and returns them sorted by
  signal strength. Plus `BtcDevice.mergedWith()` to combine repeated sightings.
* `BtcReconnectingConnection` now exposes `attempts` and `lastError` for UIs that
  show reconnect progress.
* **Connection RSSI (macOS)**: `BtcConnection.readRssi()` reads the live signal
  strength of an open link via `IOBluetoothDevice`. Gated by the new
  `BtcPlatformCapabilities.canReadConnectionRssi` flag; Android, iOS, Windows and
  Linux throw `BtcUnsupportedException` (no public Classic API for connection
  RSSI). Discovery-time RSSI stays available everywhere on `BtcDevice.rssi`.
* **Linux**: the plugin registers an auto-accepting BlueZ pairing agent
  (`org.bluez.Agent1`), so Secure Simple Pairing ("just works") devices (ESP32,
  most HC-05/06) pair from `bondDevice()` without a desktop dialog. Devices that
  require typing a PIN/passkey still need a system agent.

## 0.1.2

### Added
* **Auto-reconnect**: `connectWithReconnect()` returns a `BtcReconnectingConnection`
  that transparently re-establishes the link when it drops, with a configurable
  `BtcReconnectPolicy` (exponential backoff, max attempts, per-attempt timeout).
  Its `input` and `state` streams are stable across reconnects, so you subscribe
  once. New `BtcReconnectState` enum.

### Changed
* Discoverability: lead the package `description`, README title and opening with
  the terms developers actually search (Bluetooth Classic, RFCOMM/SPP, serial,
  ESP32, HC-05) so the package surfaces for those queries.
* Docs: add a **Roadmap** section to the README, a checked list of shipped
  capabilities plus planned items.

## 0.1.1

Reliability and completeness pass across all five platforms, plus API ergonomics.

### Added
* `BtcUuid.spp`, and `connect()` / `startServer()` now default `uuid` to it. The
  common case is just `connect(address: ...)` (HC-05/06, ESP32, Arduino, ...).
* `connect()` gains an optional `timeout` (throws `BtcTimeoutException`).
* `BtcConnection.stateStream` emits `disconnecting` → `disconnected` on `finish()`/`close()`.
* `BtcStreamSink` gains `writeString`, `writeBytes`, `addStream` and `allSent`.
* `BtcDiscoveryException` for `discoveryFailed` errors.

### Fixed
* **Android**: marshal method/event-channel work to the main thread; shared atomic
  connection ids; receivers emit an initial snapshot and use the API 34
  exported-receiver flag; no more orphaned permission/activity futures.
* **Windows**: register the per-connection/server/`bond_state` event channels
  (inbound data was dropped); deliver accepted clients; publish an SDP record;
  honor `secure`; surface `WSAStartup` failure; `setDiscoverable` via
  `BluetoothEnableDiscovery`.
* **Linux**: discovery, adapter state/power, discoverability, paired-device listing
  and pairing now run over the **BlueZ D-Bus API** (`org.bluez`) as the primary
  path, so they work for an **unprivileged** user (no root / CAP_NET_RAW).
  Discovery is event-driven via BlueZ signals (BR/EDR-filtered) with live adapter
  on/off; raw HCI is an automatic fallback. Connect/server/data use AF_BLUETOOTH
  RFCOMM, with the channel resolved from the UUID via SDP. Bundled GoogleTest
  bumped to v1.15.2 so the example configures on CMake 4.x.
* **macOS**: device discovery, accepted-client delivery, async connect/write,
  main-thread events, and pairing via `IOBluetoothDevicePair` (unpair via System
  Settings).
* **iOS**: real adapter-state stream via CoreBluetooth; `isEnabled` from the radio
  state with an MFi-accessory fallback.

### Changed
* Capability flags and the documentation tables reflect each platform's real support.
* SDK constraint set to `>=3.3.0 <4.0.0`.

> Note: Android, Windows and Linux are verified on-device. macOS native code is
> reviewed but should be compiled on macOS before production use.

## 0.1.0

* Initial release.
* Unified Dart API for Bluetooth Classic (RFCOMM) communication.
* **Android**: Full support (discovery, pairing, connect, server, discoverability).
* **Windows**: Discovery, pairing, connect, server via Winsock2/AF_BTH.
* **macOS**: Discovery, pairing, connect, server via IOBluetooth.
* **Linux**: Discovery, connect, server via BlueZ/RFCOMM. Pairing requires external tools.
* **iOS**: MFi accessory support via ExternalAccessory framework.
* Platform capabilities API for runtime feature detection.
* Multiple simultaneous RFCOMM connections.
* Stream-based data I/O with `BtcConnection`.
* Typed exception hierarchy (`BtcException` and subtypes).
* Example app with 7 screens demonstrating all features.
