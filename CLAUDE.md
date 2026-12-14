# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repository is

A library of Bash scripts shared by the Futur-Tech deployment repositories (`futur-tech-*`). There is no build, no package and no test suite: each file at the root is either an executable tool or a file of functions to `source`.

## How it is distributed (read this before changing anything)

Other repositories do not depend on this one through git. Each of them has an `ft-util/` directory containing a copy of `deploy_ft_util`, which deletes its local `ft_util_*` files and downloads them again from `raw.githubusercontent.com/Futur-Tech/ft-util/main`.

Consequences:

- Whatever lands on `main` reaches every repository at its next `./deploy_ft_util`, then every server at its next deploy. There are no versions and no pinning.
- **Backward compatibility is the top constraint.** Before changing the behaviour of a function or a script, find its callers in the other Futur-Tech repositories. GitHub code search (`gh search code --owner Futur-Tech <name>`) is only partly indexed for this organisation, so also search the local clones, which sit next to this repository (`../futur-tech-*`), and compare them with their remote HEAD (`git ls-remote`).
- Callers rely on details that look like bugs: functions that call `exit`, unquoted arguments that get split, return codes. Keep them unless every caller is checked. To add a behaviour, add an opt-in (a new optional argument, or a new function) instead of changing the default.
- A new `ft_util_*` file must be added to `deploy_ft_util` and described in `README.md`. Repositories that keep a trimmed copy of `deploy_ft_util` will not get it until they add the line.

## Checks

```bash
bash -n ft_util_docker          # syntax, one file
shellcheck ft_util_docker       # lint, one file
```

Only `ft_util_docker` is shellcheck-clean today. The other files have findings left on purpose (splitting that callers rely on). When touching one, do not quote variables just to silence shellcheck: check that the change is neutral for callers, or add a targeted `# shellcheck disable=SCxxxx` with the reason.

The scripts target Debian servers (GNU coreutils, bash 5, `readlink -f`, `sed -i`, `cp --preserve`). Most of them cannot run on a macOS workstation, and Docker is not installed there. To test without a server, put a fake `docker` (or other command) and a fake log script first in `PATH`, source the file under `bash` (not zsh), and compare the old and the new file on the call patterns of the real callers. State in the pull request what was not tested on a real server and give the commands an admin should run there.

## Architecture

Two kinds of files:

- **Executables**, called with arguments: `ft_util_log`, `ft_util_file-deploy`, `ft_util_conf-update`, `ft_util_bak-cleaner`, `ft_util_pkg`, `ft_util_sshauth`, `ft_util_sshkey`. Except `ft_util_log`, they source `ft_util_inc_var` themselves.
- **Function files**, to `source`: `ft_util_inc_var`, `ft_util_inc_func`, `ft_util_docker`, `ft_util_usrmgmt`, `ft_util_sudoersd`, `ft_util_kerberos`. Every function is followed by `export -f`, so scripts started by the caller can use it too.

The shared contract comes from `ft_util_inc_var`, which the calling script sources first. It sets, from `$0` of the caller:

- `S_NAME`, `S_DIR`, `S_DIR_PATH` (name and directory of the calling script),
- `S_LOG`, the path of `ft_util_log`, looked for next to the script, then in `ft-util/`,
- `LOG_FILE` (default next to the script, several paths separated by spaces are accepted) and `LOG_DEBUG` (default `false`), unless the caller exported them before.

Every function logs with `$S_LOG -s <severity> -d "$S_NAME" "message"`. Things to know about `ft_util_log`:

- Severities: `alert`, `crit`, `err`, `warn`, `info`, `debug`. `debug` lines are dropped unless `LOG_DEBUG=true`.
- A number is accepted as severity: `0` is `info`, anything else is `err`. This is why functions write `$S_LOG -s $exit_code ...`.
- `-i` reads the message from stdin, one log line per input line, and must be the last option.
- It prints to stdout and appends to every file of `LOG_FILE`.

Exit behaviour: helpers named `run_cmd_*` in `ft_util_inc_func` and the `docker-compose_*` helpers call `exit` on failure, because deploy scripts want to stop at the first error. The variants ending with `_noexit` return the error code instead. Unattended scripts (cron jobs) that need a rollback must use the `_noexit` variants. New functions that can fail follow the same pair.

In `ft_util_docker`, the compose helpers take `"file1.yml,file2.yml" ["env_file"] ["profile1,profile2"]` and pass them unquoted to `docker-compose_arg`: an empty argument is dropped and paths with spaces are not supported. This is the documented contract, not something to fix in place.

## Conventions

Code style: `#!/usr/bin/env bash` (or `#!/bin/bash`), 4 spaces, `function name() {`, a usage comment above each function, `export -f name` after it, `local` for every variable of a function. Function names in `ft_util_docker` keep their historic hyphen (`docker-compose_up`).

`README.md` has one section per file with its dependencies. `ft_util_inc_func` and `ft_util_docker` list each function there: update the list when adding or changing one.

Writing style in comments, docs, commits and pull requests:

- no em dash (use a comma, a period or parentheses),
- never the word "stanza" (say "block" or "lines"),
- commit subjects are imperative, sentence case, without a trailing period.

Git:

- work on a `feature/<short-description>` branch created from an up-to-date `main`,
- never commit or push to `main`, never force-push,
- open a pull request and do not merge it.

A pull request that changes behaviour lists the callers that were checked and what each one relies on, the behaviour changes existing callers will see, and what was not tested.
