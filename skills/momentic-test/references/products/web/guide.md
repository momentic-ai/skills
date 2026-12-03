# Write browser tests

Run saved tests with:

```bash
npx momentic run <test-path>
```

When validating a saved browser test for unattended execution, set the `CI`
environment variable to `true` for the `momentic run` command. This skips CLI
confirmation prompts, disables live terminal redraws, and allows failure
recovery when enabled. Successful runs can update step caches, including on the
configured `gitMainBranch` and branches listed in `gitProtectedBranches`.

Failure recovery lets Momentic use AI to restore the browser to a state where
an eligible failed step can succeed, then retry that step. For example, it might
dismiss an unexpected popup before retrying a click. If a test passes after
recovery, report the recovery and inspect the step that triggered it before
calling the test stable.

Use `--remote-browser-region westus3` for hosted browsers. Add
`--upload-results` when a shareable result is needed; return only printed URLs.

Read [Authoring](authoring.md) when choosing steps or editing YAML.
Read [Troubleshooting](troubleshooting.md) when a failure blocks validation.

For approved side effects, save without previewing, then run the saved step
once with `momentic_run_step` and continue in the same session.

Except for approved side effects, preview adjacent steps with
`momentic_preview_steps`; use `momentic_preview_step` for an uncertain
individual target.

Find reusable modules with `momentic_module_recommend`.
Read [Pass module inputs](authoring.md#pass-module-inputs) when supplying inputs.
