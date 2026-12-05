# Choose a Mo session target

Mo's **Mac** environment provisions a remote macOS desktop and controls the full
desktop, including workflows across apps. Start it in Mo's composer or through
the `qa` CLI when the installed build, server, and workspace support Mac launch.
The CLI host OS is separate from the target. If your workspace does not offer
**Mac**, report that rather than substituting another target. A build is
optional. Without one, Mo starts a clean Mac. Mac effort is high or lower; `max`
is rejected.

The Mac options are hidden from `qa start --help`.

## Start a Mac CLI session

For a clean Mac, run:

```bash
session_json=$(qa start "$brief" --effort "$effort" --macos)
session_id=$(jq -r .sessionId <<<"$session_json")
```

Add `--macos-build "$build_id"` to use an uploaded Mac build. Do not use
`--setup` for Mac starts.

For a private Mac target, add `--tunnel "$tunnel_id"` using the selected
tunnel from [Tunneling](tunneling.md). The server must support Mac Connector
access.

## Mobile sessions

For mobile bug-bash sessions, reuse an existing uploaded build by its immutable
tag or upload an Android APK or iOS simulator `.app`, then run it on a Mo-managed
device. This `qa start` flow does not launch a local simulator or Android Virtual
Device. See [Mobile bug bash](mobile-bug-bash.md) for build selection and session
steps.
