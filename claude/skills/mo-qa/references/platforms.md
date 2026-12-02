# Hosted Mo targets

The hosted MCP start tool starts web, Android/iOS mobile, and GitHub PR sessions;
it does not expose Mo's macOS desktop target. The MCP client OS does not select
the Mo target. For full-desktop macOS QA across apps, select **Mac** in the Mo
composer. If the workspace does not offer it, report that rather than
substituting a web or mobile session.

For mobile sessions, choose an uploaded build or a configured AWS Device Farm
target from [Configuration](configuration.md). A hosted run uses that target,
not a simulator or Android Virtual Device on the client machine.
