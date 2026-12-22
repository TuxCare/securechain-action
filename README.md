# TuxCare CLI GitHub Action

Runs the [TuxCare CLI](https://securechain.tuxcare.com) (`tuxcarectl`) gate
against your repository and uploads its findings to GitHub code scanning.

The action is `TuxCare/tuxcarectl-action`. Its old name,
`TuxCare/securechain-action`, gets each release too, with the same files:
each workflow that names it keeps working, with the same inputs and outputs.
Move to `TuxCare/tuxcarectl-action` when you can.

This repository holds no CLI source. The action downloads the released binary
for a **pinned** version through the same install script every customer uses
(`https://repo.tuxcare.cloud/get/tuxcarectl`).
For the default version, the release this action was published with, the
action holds the sha256 of that release's `checksums.txt`. Before anything
runs, it checks the `checksums.txt` of the download host against that
sha256, and the install script against its line in that list. The install
script then checks the binary against the same list, and checks the TuxCare
signature of the list when `openssl` is installed. A host that serves other
files stops the step with exit 7. For another `version` the action has no
sha256: it prints a warning, and only the install script of that release
checks the download. Pin the action at the tag of that release instead. Then
the action runs `securechain check`. The default version is the release this
action was published with: `v0.1.121`.

With `command: registry` the action writes the registry credential into a
directory for the job, for the job's own install step, and runs no gate. A
workflow runs it before its install, and runs the action again after the
install for the gate: the install needs the credential, and `check` needs
the installed tree.

## Usage

```yaml
on: [push, pull_request]
permissions:
  contents: read
  security-events: write   # for the SARIF upload
jobs:
  securechain:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: 22 }
      # The credential first: npm ci reads it from the job directory.
      - uses: TuxCare/tuxcarectl-action@v0
        with:
          command: registry
          portal-token: ${{ secrets.TUXCARE_PORTAL_TOKEN }}
      - run: npm ci --ignore-scripts   # no install scripts in the job with the token
      # Then the gate, over the installed tree. `if: always()` runs it after
      # a failed install too: its last step removes the job's credential.
      - uses: TuxCare/tuxcarectl-action@v0
        if: always()
        with:
          portal-token: ${{ secrets.TUXCARE_PORTAL_TOKEN }}
          registry-login: none
```

The two uses of the action get the portal token, and the step `npm ci` does
not. But a program of that step can go on running in the later steps, or
change them through `GITHUB_ENV` and `GITHUB_PATH`, and read the token
there (doc 10). So the job runs no install script of your dependencies:
`npm ci --ignore-scripts` installs the packages, and the gate reads the
installed tree. For a Maven or Gradle project, the gate itself runs the build
of the project in this job (the first case of "These cases keep a portal
token in reach", below). Run the install scripts, the build, and the tests
in a job with no portal token, as the job `build` of the CI sign-in below. A project
that installs TuxCare builds needs the registry credential in that job too,
and there the code of your dependencies can read the token: use a token of
this one repository (the portal preset "CI token (one repository)").

### Sign in with the OIDC token of the job

The job can sign in with its OIDC token in place of a stored portal token,
so that the repository keeps no portal token in a secret (doc 19 §1, "The
CI sign-in"). Give the job the permission `id-token: write`, give the action
`portal-url` (the address of your workspace, with no slash at the end), and
leave out `portal-token`. The CLI asks the token service of the runner for a
token with the portal URL as its audience, and the portal trades it for a
portal token of one hour at most. A trust rule of the workspace must name the
repository (Settings › CI sign-in in the portal).

```yaml
on: [push, pull_request]
permissions:
  contents: read
jobs:
  securechain:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      id-token: write          # for the CI sign-in, in this job only
      security-events: write   # for the SARIF upload
    env:
      TUXCARE_PORTAL_URL: https://acme.example.com   # for the steps of the guard
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: 22 }
      - uses: TuxCare/tuxcarectl-action@v0
        with:
          command: registry
          portal-url: https://acme.example.com
      - run: tuxcarectl guard check && tuxcarectl guard setup --ci   # the locked versions, then npm through the guard
      - run: npm ci --ignore-scripts   # no install scripts in the job with id-token: write
      - uses: TuxCare/tuxcarectl-action@v0
        if: always()
        with:
          portal-url: https://acme.example.com
          registry-login: none
  build:
    needs: securechain
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: 22 }
      - run: npm ci              # the install, with the install scripts of your dependencies
      - run: npm test            # the build and the tests of your project
```

GitHub gives `ACTIONS_ID_TOKEN_REQUEST_TOKEN` and
`ACTIONS_ID_TOKEN_REQUEST_URL` to each step of a job with `id-token: write`.
With them, any program of the step can ask for an OIDC token for the portal,
and trade it for a portal token: the install scripts of your dependencies
too. The CLI removes them from the environment of each program that it starts
(doc 10), not from the shell of the step or its other processes. On Linux
the shell of a step keeps them in `/proc/<pid>/environ` for its whole
life, and each process of the same user can read that file: an `unset` in
the step does not change it. A program of an earlier step can also go on
running in the later steps, or change them through `GITHUB_ENV` and
`GITHUB_PATH`.

So keep the code of your dependencies out of the job with
`id-token: write`, as the example does:

- The job `securechain` checks the locked versions with `guard check`, and
  installs through the guard (`guard setup --ci`) with
  `npm ci --ignore-scripts`, which runs no install script. The gate reads
  the installed tree. The job sets `TUXCARE_PORTAL_URL` for the steps of the
  guard, which run the CLI outside the action. Each command of the CLI that
  talks to the portal signs in on its own, so `guard check` and the guarded
  install add sign-ins to the budget of the workspace in one UTC hour (doc 19 §1, the quota `ci_exchange_audit_rows_per_hour`).
- The job `build` has no `id-token: write`. It installs again, and runs the
  install scripts, the build, and the tests. `needs: securechain` starts it
  after the gate passed. The job `build` installs on its own runner, outside
  the guard: a version that the portal marks malicious after the job
  `securechain` ran can install there, and its install script runs.
- Give `id-token: write` to the job `securechain` only, not to the whole
  workflow: each job gets the permissions of the workflow.

These cases keep a portal token in reach of the code of your dependencies:

- A Maven or Gradle project runs its build in the job of the gate:
  `securechain check` runs `mvn`, `gradle`, or the `./gradlew` of the project
  to read the tree. This runs the build scripts, the plugins, and the build
  extensions of the project, and the wrapper jar of Gradle (doc 10). `check`
  has no option that keeps the build out. So do one of these:
  - Run `sca` in two jobs of your own in place of the gate (doc 03, "Two
    jobs: the build of a Maven or Gradle project in a job with no token"). A
    job with no portal token and no `id-token: write` runs `tuxcarectl sbom
    --preview --output sbom-preview.json --save-jvm-trees jvm-trees.json`,
    and uploads `jvm-trees.json` as an artifact. A job with the token names
    the first job in `needs`, downloads the artifact, runs `tuxcarectl sca
    --jvm-trees jvm-trees.json --fail-on high`, and starts no build. Both jobs
    need the same CLI release, a release after v0.1.120, and a git checkout of
    the same commit. Run the job with the token on a runner as the last case
    of this list says. This gate fails on vulnerabilities. It does not fail on
    a tree that is not hardened, as `check` does.
  - Or accept the risk: run the action only on code that you trust, for
    example the protected branches, with a token of this one repository that
    expires (the portal preset "CI token (one repository)").
- A flag stops no code that the project gives to the package manager: Yarn 1
  with a cold cache runs the `prepare` script of a git dependency and the
  install scripts of its dependencies, and pnpm loads the pnpmfile and the hooks of a config dependency and Yarn 2
  and later load the plugins of the project. A project can also ship its
  own Yarn (`yarnPath`, `yarn-path`), or select a package manager release
  through Corepack (`.corepack.env`), which runs before the flags act (doc 10).
  Use these package managers in the job `securechain` only for a project with
  no git dependency, no such file (also none in `configDependencies` of pnpm), no own Yarn, and no Corepack release of
  the project.
- A git dependency in the lockfile can run its own code in the job
  `securechain` while npm prepares it: npm 10 (the npm of Node 22) runs its
  `prepare` script also with `--ignore-scripts` (measured with npm 10.9.11).
- A project that installs TuxCare builds needs the registry credential in the
  job `build` too. When that job gets it with the sign-in, it needs
  `id-token: write`, and the code of your dependencies in it can get a
  portal token.
- A self-hosted runner that keeps its files between jobs, or shares its user
  with other runners, lets the code of another job read the token, or change
  what a later job runs. Run the job `securechain` on a runner that GitHub
  hosts, or on a runner that shares no user and no folder with the runners of
  the other jobs.

With `portal-token` set, the CLI uses that token, and does not sign in. A
job that has `id-token: write` for another service and keeps its portal
token in a secret changes nothing.

`@v0` follows the promoted release of the 0.x line: a new release reaches
`@v0` after a soak of 48 hours. `@v0.1.121` pins one release of the
action, which pins one release of the CLI, and a pin can name a new release
on the day of its tag.

Before the command, the action runs `securechain registry env --job-dir` into
`$RUNNER_TEMP/securechain-job`, masks each value, and exports to the job
`TUXCARE_TOKEN` and the variables that name the directory's two files:
`NPM_CONFIG_USERCONFIG` for npm, pnpm and yarn classic, and `NETRC` for pip,
pipenv, pdm, uv and poetry (doc 03, "securechain registry"; doc 99 Q81,
Q82). A later step's `npm ci` or `pip install` in the same job reads the
credential from there, and `~/.npmrc` and `~/.netrc` stay as they were. That
is why the install step comes after the `command: registry` use, and the
gate's use sets `registry-login: none`: the credential is in place, and the
gate needs no second read. `registry-login: none` also suits a tenant whose
registry credential nobody has set yet: `check` needs none, and the
credential step would stop the job at exit 3.

yarn berry and bun read neither file. For a yarn berry project, a `dir` with
`.yarnrc.yml` or a berry `yarn.lock`, the action also writes a
`${TUXCARE_TOKEN:-}` reference into `~/.yarnrc.yml`, which stops no other
project while the variable is unset, with `--keep-source`, so berry's source
there stays as it was. For a bun project, a `dir` with
`bun.lock` or `bun.lockb`, it keeps a copy of bun's `.npmrc` in the job
directory and writes the token into the file (doc 99 Q91), but only when
no entry of `bun.lock` would send it to another host (doc 99 Q93): a
package that resolves through the TuxCare registry with its URL elsewhere, or a
GitHub or git dependency. A scope you route to your own registry, and a tarball
dependency, do not count. Otherwise bun gets no credential, and the log says
which host `bun.lock` names and to re-resolve the lockfile against the
registry. A project with
only `bun.lockb` gets none either: write `bun.lock` with `bun install
--save-text-lockfile`. When bun's `.npmrc` is a symbolic link, the step writes
nothing through it, says so, and bun gets no credential. The action's last
step puts the file back and removes the job directory. It runs in the gate's
use, so give that use `if: always()`: a failed install skips it otherwise. The
runner empties `$RUNNER_TEMP` after each job, but a self-hosted runner keeps
its home directory, and bun's `.npmrc` with it.

## Inputs

| input | default | meaning |
|---|---|---|
| `version` | `v0.1.121` | CLI release to run, `vX.Y.Z`. The default release is pinned by the sha256 of its `checksums.txt`; another release gets a warning. |
| `command` | `check` | `check` is the gate; `status` reads without gating; `registry` writes the job directory for a later install step and runs no gate |
| `dir` | `.` | project root |
| `args` | | extra arguments, e.g. `--fail-on medium --baseline .securechain-baseline` |
| `portal-token` | | TuxCare portal token, passed to the CLI as `SECURECHAIN_PORTAL_TOKEN`, the name that each CLI version reads and keeps from the programs it starts; a `TUXCARE_PORTAL_TOKEN` of the job is unset. Leave it out for the CI sign-in (above) |
| `portal-url` | | the address of your workspace, passed to the CLI as `TUXCARE_PORTAL_URL` and `SECURECHAIN_PORTAL_URL`; the CI sign-in needs it. Empty: the CLI's default portal, or the `TUXCARE_PORTAL_URL` (else `SECURECHAIN_PORTAL_URL`) of the job. With `portal-token`, give the URL here: the token goes as `SECURECHAIN_PORTAL_TOKEN`, and a CLI release that holds SC-3522 stops at exit 5 when the job sets the URL only as `TUXCARE_PORTAL_URL` (v0.1.93 sends the token to that URL, and a release before the rename sends it to its default portal) |
| `registry-login` | `job-dir` | `job-dir` writes the job directory and exports its variables, and gives a berry or a bun project its own step; `none` writes and exports nothing, and is refused with `command: registry`. `reference` and `plain`, the routes until 28 September 2026, are refused |
| `sarif` | `true` | for `check`: write SARIF and upload it to code scanning |
| `fail-on-findings` | `true` | fail the step when the command exits non-zero |

## Outputs

`exit-code` (the CLI's exit code; `1` means findings failed the gate) and
`sarif-file`.

## Exit codes

`0` clean, `1` findings failed the gate, `2` usage, `3` auth (no token, or
the portal refused the token, the tenant or the registry-credential
request), `4` portal (the portal could not give data the tool can trust:
unreachable, `5xx`, stale, or an answer that failed a check), `5` the
toolchain would not resolve. The CLI's own documentation (doc 03, "Exit
codes") has the full table.
