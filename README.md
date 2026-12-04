# m_extension_server

Flutter plugin for running M-Extension-Server:

- Android: in-process Dalvik extension bridge.
- iOS device: in-process OpenJDK Zero interpreter, loaded lazily without JIT.
- macOS, Linux, Windows: standalone Java process.

On iOS, `pod install` downloads checksum-pinned runtime artifacts and creates
`OpenJDKRuntime.xcframework`. The host must embed that framework without linking
it at launch; see Mangayomi's Podfile integration.

```dart
await MExtensionServer().startServer(port);
await MExtensionServer().stopServer();
```

The iOS runtime supports physical devices only. The server listener pauses in
the background and resumes when the app becomes active.

## Bundled components

Each release publishes runtime bundles that repackage, unchanged:

- Eclipse Temurin JRE 21, GPLv2 with the Classpath Exception, from
  <https://adoptium.net>; every bundle keeps the runtime's own legal files.
- MExtensionServer, Mozilla Public License 2.0, built from
  <https://github.com/codychen98/M-Extension-Server>, where the source of the
  bundled version is available.

The JNI headers under `ios/include/` are the OpenJDK versions and keep their own
GPLv2 with Classpath Exception terms. The notices for the embedded iOS runtime
are in `ios/RuntimeSources/THIRD_PARTY_NOTICES.md`.
