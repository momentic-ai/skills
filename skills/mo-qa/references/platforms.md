# Choose a Mo session target

The Mo sessions covered here target web apps or Android and iOS mobile apps.
The machine running `qa` is the CLI host; it does not choose the app target.

The `qa` CLI has macOS binaries. Check the [Mo CLI package page](https://www.npmjs.com/package/qa)
for current host and Node requirements. If you build an iOS simulator app
locally, use macOS with Xcode; a prebuilt app can come from CI.

The mobile bug-bash session uploads an Android APK or iOS simulator `.app` and
runs it on a Mo-managed device. This `qa start` flow does not launch a local
simulator or Android Virtual Device. This public Mo skill does not test native
macOS apps. See [Mobile bug bash](mobile-bug-bash.md) for the build and session
steps.
