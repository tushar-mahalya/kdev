# Changelog

All notable changes are recorded here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow
[Semantic Versioning](https://semver.org/).

## [Unreleased]

### Changed
- The repository moved to the kdev-cli organization: it is now
  <https://github.com/kdev-cli/kdev>. Old links, clones and
  `uv tool install git+https://github.com/tushar-mahalya/kdev` redirect.
- The minimum versions of two dependencies are now the ones kdev works with:
  typer 0.27.2 (0.27.0 and 0.27.1 crash when a command fails) and questionary 2.1
  (2.0 fails on every numbered list prompt). CI now runs the tests against the
  lowest versions the package allows, so the declared floors stay true.

## [0.2.0] - 2026-11-16

### Added
- A new home screen. Bare `kdev` in a terminal is a live menu that is usable
  at once: the box and every account's quota fill in while it is on screen, a
  running box counts down in place, and the active account's quota bar shows
  what the next box would use. Every action has a key (`1`-`4`, `s` status, `a`
  accounts, `d` doctor, `q` quits), arrows and `j`/`k` move, and the
  highlighted item shows the exact command it runs. Read-only picks return to
  the menu.
- Every list prompt is numbered; a digit picks its row at once, `j`/`k` move.
- `kdev up` draws its progress as a rail, with a clock per step and how long
  that step usually takes on this machine.
- `status` and the ready card show the time left as a draining bar that turns
  yellow at 30 minutes and red at 10.
- `kdev --help` ends with worked examples and uses kdev's palette. Usage
  mistakes are reported in the same voice as every other error, with the
  `--help` of the command being typed, and a near-miss setting or `--gpu`
  value gets a "Did you mean".
- `kdev account` (and `--json`, as `quota_resets`) and the home screen say
  when the weekly quota refills. Choosing a session length shows what each
  choice leaves of this week's quota.
- Every prompt, spinner and card sits on the same two-column gutter; a
  spinner shows its elapsed time once a wait passes three seconds. In a
  short terminal the home screen drops the logo and folds its secondary
  actions onto one line.
- `kdev workspace files` summarises each top-level folder; `--all` lists every
  file. `kdev backup --force` overrides the new restore guard (see Fixed).
- A project website at https://kdev-cli.pages.dev: the docs with search, an
  interactive architecture explorer and the changelog. The README, PyPI page and
  citation now link to it.
- Colour terminals show a five-line pixel kdev header on the home screen and in
  setup; every other command gets one line, `›_ kdev › status`, with its
  context on the right. ASCII terminals and `NO_COLOR` use plain titles.
  Piped output, JSON, logs and SSH command output stay clean.
- CI reports test coverage from one Linux matrix job and includes the coverage
  table in each pull request's job summary.
- `uv run basedpyright` type-checks `src` and `tests` in basic mode; it runs on
  every commit with the pre-commit hooks and in CI with the other checks.
- `kdev forward` opens one or more localhost port forwards to services on the
  box, including `LOCAL:REMOTE` mappings, with clear checks for occupied local
  ports and services that are not listening remotely.
- `kdev history` shows recent saved sessions, including who ran them, their
  status, file count and restore state; `-n` limits rows and `--json` emits
  the same data for scripts.

- The box warns every open shell and the session log once at 15 minutes and
  once at 5 minutes before the session ends.

### Changed
- The terminal UI uses a geometric KDEV wordmark and terminal badge, consistent rounded
  workspace and result cards, clearer account quotas, and grouped command
  help. Tables and next actions adapt to
  narrow terminals without dropping values. Light/dark terminal colors,
  ASCII and monochrome prompts remain usable; live refresh is limited to 8 Hz.

### Fixed
- Simultaneous `kdev up` clients elect the lowest live version, stop their
  own duplicates with version-specific logs and confirmed cancellation, and
  join the winner. Rejected concurrent saves can join an accepted run;
  uncertain submissions are never automatically retried.
- Status, logs and stop commands find an older active winner hidden by newer
  cancelled runs. Unconfirmed startup output cannot displace its saved files,
  and SSH session identity is checked before startup confirmation or restore.
- `kdev config set gpu tpu` lowers `hours` to 9h if it was above the TPU cap,
  preventing repeated warnings on `kdev up`.
- `kdev logs` hides the kernel's debugger start-up warnings; `--all` still
  shows them.
- `kdev status` took 13s on a large workspace: reading one version's state paged
  through its whole file listing. It now stops after the first page (5.5s), and
  Kaggle and ssh are asked at once. `history` reads versions in parallel and
  remembers ended ones (61s, then 1.2s on a repeat run). `doctor` checks
  accounts in parallel.
- Every command minted a new Kaggle access token, often several, and wrote it
  into `~/.kaggle/credentials.json` -- the official CLI's own login. Tokens are
  now reused until near expiry and only ever written to kdev's own files.
- Offline, every networked command died with "unexpected error"; accounts now
  show "could not reach Kaggle", and `doctor` reports it as a check.
- A transient Kaggle error while reading the notebook could make `kdev up`
  replace the notebook's own code; only a missing notebook counts as empty now.
- `workspace share` added a second binding for a group already on the notebook.
- Non-interactive ssh and VS Code's server lost the notebook's PATH (`/opt/bin`,
  CUDA) to pam_env; the box now gives pam_env the same PATH (verified on a box).
- Changing `ssh-alias` or `tunnel-hostname` left a stale `~/.ssh/config` block,
  and the block was appended after any `Host *`, whose settings then won.
- `kdev backup` could replace the local copy with a box that never finished
  restoring; it now refuses unless `--force`.
- Piped output was wrapped at 80 columns; tables are now tab-separated and
  nothing wraps. `kdev logs | head` no longer fails; `status --json` exits 1
  when the state is unknown; `logs` on a stopped box says which run it shows.
- ASCII-only terminals crashed on `×` and `·`; they get ASCII stand-ins.
- Rate limiting (HTTP 429) is waited out, honouring Retry-After.
- The `up` progress clocks and spinner froze between log lines during a long
  silent step; an interrupted step was drawn as done.
- Piped hints and next steps went to stdout between data rows; they now go
  to stderr, and tables are real tab-separated values.
- Some ssh calls had no timeout and could hang `up`, `restore` or `down`.
- The tests no longer download cloudflared or touch the network or `$HOME`.

## [0.1.4] - 2026-09-24

### Added
- Each release carries a Sigstore-signed build provenance for its wheel and
  sdist (`kdev_cli-<version>.sigstore.json`), recorded with GitHub so that
  `gh attestation verify` can check any copy of the files. SECURITY.md says how.

## [0.1.3] - 2026-09-24

### Added
- kdev is on PyPI as `kdev-cli` (PyPI does not allow the name `kdev`):
  `uv tool install kdev-cli` or `pipx install kdev-cli`; the command is still
  `kdev`. Releases are
  published by GitHub Actions through Trusted Publishing, with an attestation
  for each file, so no upload token exists to leak.

### Changed
- Works with rich 15.

## [0.1.2] - 2026-09-24

### Fixed
- The `kdev up` status board smeared across the terminal once the box was up:
  frames repeated and lines drifted right. kdev's background ssh calls asked
  for a tty (the ssh block sets `RequestTTY yes`), which put the terminal in
  raw mode under the board. They now pass `-T`.
- `kdev up` right after a session was cancelled could build on the version
  before it and drop that session's work: Kaggle lists a cancelled version's
  files bit by bit while it says `CANCEL_REQUESTED`. `up` now waits for the
  save to finish.
- A file whose name has a space or non-ASCII letters (`notes ü.txt`) could
  never be restored: Kaggle signs its URL unescaped and urllib refused it.
- A project file named like one of the box's own (`web/static/custom.css`) was
  silently left out of every restore and backup. Only the top-level ones are
  skipped now.
- A restore killed part-way could corrupt a large file on the next start: the
  half-downloaded `.kdev-part` it left was saved, restored as a user file, and
  landed on the real file's download. Leftovers are ignored, and a download
  cut short is retried instead of kept.
- A restore killed part-way lost exec bits (e.g. `.git/hooks`) for the files it
  had already brought back. They are now recorded before the first download.
- `kdev up` straight after `kdev down` found the box still saving (Kaggle says
  RUNNING until the upload ends, about 2 min per GB), tried to connect and
  failed. It now waits for the save and starts afresh. A second `kdev down`
  says the box is already stopping instead of cancelling it, and `kdev status`
  says "stopping".
- VS Code and `ssh kaggle` failed with "Host key verification failed" on any
  machine that had not started the current box: every box has a new host key.
  The `kaggle` block no longer pins one.
- `kdev down` removed the `kaggle` block, so that machine could not reach the
  next box another machine started. With a named tunnel it now stays, and
  `status`, `backup`, `restore` and `setup` write it when it is missing.
- A file deleted in a session came back after a restore that had not finished:
  the version underneath was restored whole. Now it only fills in what that
  restore never delivered, which the box logs in `.kdev/fetched`.
- `kdev backup` kept files deleted on the box, and files from other notebooks,
  and `kdev restore --from-backup` then overwrote what the session had written.
  The backup is now an exact copy, and pushing it only adds what is missing.
- `kdev restore --from v999` reported success for a version that does not
  exist, and `--from` changed the version the box records as its base.
- `kdev workspace` said "0 file(s)" and `workspace files` "nothing saved yet"
  while a box was running: they read the running version, which has no files
  until it ends. Both now show the newest version with files.
- `kdev setup`, and every other yes/no question, stopped with "interrupted"
  when run without a terminal. They now take the default answer.

## [0.1.1] - 2026-09-23

### Fixed
- `kdev up` failed with "No runs found for this kernel (HTTP 404)" on a
  notebook that had never been run, such as one just made in the Kaggle
  editor. Kaggle reports that as a 404 rather than a status; kdev now reads it
  as "nothing running" and starts the box. The same fix covers `kdev down` and
  replacing a running box, and `kdev status` says "never run yet".
- `kdev up` renamed a notebook made in the Kaggle editor to its slug (for
  example "v0.1.0_testing" became "v0-1-0-testing"). It now keeps the title.

## [0.1.0] - 2026-09-23

First release.

### Added
- `kdev up` starts a Kaggle notebook session as an SSH box over a Cloudflare
  tunnel, or connects to the one already running, from any account or machine.
- Files persist across sessions, accounts and machines: every session restores
  the notebook's last saved `/kaggle/working`, including symlinks, empty
  directories and executable bits, which Kaggle's own snapshot drops.
- A session that is cut short, or worked in before its restore, is stacked on
  the versions it was meant to hold instead of being skipped.
- Several Kaggle accounts share one group notebook; `kdev up` asks which
  account takes over when the active one is short on quota.
- `kdev down` stops a box over ssh, or cancels it through the API as the
  account that started it when it cannot be reached.
- Commands: `up`, `down`, `ssh`, `status`, `logs`, `restore`, `backup`,
  `account`, `workspace`, `config`, `tunnel`, `doctor`, `setup`, and an
  interactive overview on bare `kdev`.
- `--json` output for `status`, `account` and `workspace files`; `-v` logs every
  Kaggle API call.
