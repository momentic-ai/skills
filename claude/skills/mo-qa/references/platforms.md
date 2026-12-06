# Hosted Mo targets

The hosted MCP start tool does not expose Mo's **Mac** environment. Select
**Mac** in Mo's composer to start a remote macOS desktop. Mo controls the full
desktop, including workflows across apps.

If your organization does not offer **Mac**, report that rather than substituting a
web or mobile session. A build is optional. Without one, Mo starts a clean Mac.
The environment supports effort up to high.

For mobile sessions, choose an uploaded build or a configured AWS Device Farm
target from [Configuration](configuration.md). A hosted run uses that target,
not a simulator or Android Virtual Device on the client machine.
