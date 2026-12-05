# Check Momentic CLI updates

Check only the selected product. Inspect `package.json` and its lockfile first.
If its local CLI is missing, compare the lockfile's resolved version and omit
its `npx` version command; `npx` can download a temporary package. The
read-only `npm view` command checks the published `latest` version.

For a browser task, run only the Momentic checks:

```bash
npx momentic --version
npm view momentic version
```

For an Android or iOS task, run only the Momentic Mobile checks:

```bash
npx momentic-mobile --version
npm view momentic-mobile version
```

Run only the checks for the selected product. If `latest` is newer than the
installed or lockfile version, report both versions, recommend upgrading to
`latest`, and ask the user for approval. If approved, update the dev dependency
to `latest` through the project's detected package manager, then repeat the
version check and use the same launcher and version for task commands. If the
user declines, keep the project pin. An interactive CLI prompt can perform this
update and exits after installing; accept it only after approval, then rerun the
task. If a pinned local package is missing, do not run `npx`: after approval,
install the approved latest through the project package manager; if declined,
install the lockfile-resolved version. Run task commands only after the selected
version is available locally. If no pin exists, ask before installing latest;
do not let unversioned `npx` fetch it.

The `npx momentic@latest upgrade` and `npx momentic-mobile@latest upgrade`
commands can also migrate project config and test files. Ask before running
them, and do not use them just to check a version.
