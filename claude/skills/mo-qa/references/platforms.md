# Hosted Mo targets

Use `momentic_mo_start_macos_session` to start a remote macOS desktop through
hosted MCP. For a request in Mo's composer, select **Mac** there. Mo controls
the full desktop, including workflows across apps.

If the hosted Mac tool is unavailable or the organization lacks Mac access,
report that rather than switching tools or targets. A build is optional.
Without one, Mo starts a clean Mac.

For mobile sessions, choose an uploaded build or a configured AWS Device Farm
target from [Configuration](configuration.md). A hosted run uses that target,
not a simulator or Android Virtual Device on the client machine.
