# Choose a test target and host

Use `momentic` for web tests and `momentic-mobile` for iOS or Android tests.
Choose the CLI from the app under test, not the machine running it.

| Test target | CLI |
| --- | --- |
| Web | `momentic` |
| iOS | `momentic-mobile` |
| Android | `momentic-mobile` |

Run web tests with `npx momentic run <test-path>`. Run iOS and Android tests
with `npx momentic-mobile run <test-path>`. macOS is a supported host for both
CLIs, not a target in their test-file formats. Check the
[web CLI](https://www.npmjs.com/package/momentic) and
[mobile CLI](https://www.npmjs.com/package/momentic-mobile) for current Node
and OS requirements.

Remote iOS simulators run on Momentic's infrastructure and need no local Xcode
once a build is available. Local iOS simulators require macOS, Xcode, Xcode
Command Line Tools, and `idb`. Remote and local Android emulators require
Android SDK platform-tools (`adb`) and `ANDROID_HOME` or `ANDROID_SDK_ROOT` set
to the SDK directory. Remote emulators do not require local Java, Android
Studio, or a local emulator image. Local Android Virtual Devices additionally
require JDK 24 or later and Android Studio.

See the [web quickstart](https://momentic.ai/docs/quickstart/web),
[iOS simulator guide](https://momentic.ai/docs/platforms/ios/simulators), and
[Android emulator guide](https://momentic.ai/docs/platforms/android/emulators)
for setup.
