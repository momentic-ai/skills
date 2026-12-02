# Choose a Mo session target

Select **Mac** in Mo for a full-desktop macOS QA session, including workflows
across apps. If the workspace does not offer it, report that rather than
substituting another target. This CLI skill covers web and Android/iOS mobile
sessions; running `qa` on macOS does not select the Mo environment, which is
separate from Momentic YAML test targets.

The `qa` CLI has macOS binaries. Check the [Mo CLI package page](https://www.npmjs.com/package/qa)
for current host and Node requirements. If you build an iOS simulator app
locally, use macOS with Xcode; a prebuilt app can come from CI.

The mobile bug-bash session uploads an Android APK or iOS simulator `.app` and
runs it on a Mo-managed device. This `qa start` flow does not launch a local
simulator or Android Virtual Device. See [Mobile bug bash](mobile-bug-bash.md)
for the build and session steps.
