# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## MOST IMPORTANT RULE: Never lose a test case

A test case may only disappear when the production code it asserts is **removed**. When production
code is **moved** — refactored, renamed, split, relocated into another class — the test moves with
it and keeps asserting the same behaviour against the new API.

* **Integration tests must never be deleted.** They assert functionality, and functionality
  survives a refactoring. Point them at the new entry point instead.
* **Unit tests** assert concrete lines. They may go only together with the lines they cover. If
  those lines moved, the unit test moves too — rewritten against whatever now owns them.
* "Superseded by another test" is not a reason to drop a case. Move it, then let the redundancy be
  a separate, explicit decision.

## Project Overview

DDEV-based development environment for **Apache Solr for TYPO3** - an enterprise search integration extension. This is the **`release-13.2.x`** branch: it runs the EXT:solr 13.2.x stack, the main EXT:solr extension and its add-ons (tika, solrconsole, solrfal, solrdebugtools, etc.).

**Tech Stack:** PHP 8.2, TYPO3 13.4 LTS, Apache Solr 9.10 (Apache Solr 10 with [ext-solr#4903](https://github.com/TYPO3-Solr/ext-solr/pull/4903)), MySQL 8.0, DDEV

**Important:** Code must work with TYPO3 13.4. EXT:solr 13.2.x receives ports from `main` (TYPO3 14), collected in [ext-solr#4893](https://github.com/TYPO3-Solr/ext-solr/issues/4893); a port must not pull in TYPO3 14 only APIs.

## Essential Commands

### Running Tests
```bash
# Unit tests
ddev composer tests:solr:unit
ddev composer tests:tika:unit
ddev composer tests:solrfal:unit
ddev composer tests:solrconsole:unit

# Integration tests (EXT:solr runs them in parallel with paratest)
ddev composer tests:solr:integration
ddev composer tests:tika:integration
ddev composer tests:solrfal:integration
ddev composer tests:solrconsole:integration

# With PHPUnit/paratest arguments
ddev composer tests:solr:integration -- --filter=IndexerTest
```

Paratest starts one process per CPU, and the `solr-tests` container creates one Solr core set per
CPU it sees (`PARATEST=on` in `.ddev/docker-compose.solr.yaml`). If the two numbers differ, set
`PARATEST_NUM_WORKERS` there and pass the same number as `--processes`. The test databases live in
the RAMFS MySQL `db-tests` (`.ddev/docker-compose.ramfs.yaml`).

### Code Quality
```bash
# Static analysis (PHPStan level 5, see packages/ext-solr/Build/Test/phpstan.neon)
ddev composer tests:solr:phpstan
ddev composer tests:tika:phpstan
ddev composer tests:solrfal:phpstan

# Code refactoring with Rector
ddev composer tests:solr:rector-check    # Dry run
ddev composer tests:solr:rector          # Apply changes

# Code style fix (TYPO3 Coding Standards)
ddev composer t3:standards:fix
```

### Environment Management
```bash
ddev start                      # Start environment
ddev solr:clean:ddev-site       # Reset to initial state (also empties the Solr volumes)
ddev solr:enable <addon>        # Enable: tika, news, solrconsole, solrfal, solrdebugtools
```

## Architecture

### Multi-Repository Structure
The `packages/ext-*` folders are **separate git repositories** cloned into this development environment - not a monorepo. Each extension has its own repository at https://github.com/TYPO3-Solr/.

**Important:** The add-ons do not branch for every EXT:solr minor. `ddev clone` checks out the
branch of the same name, or else the newest older `release-13.*.x` of the add-on:

| Repository | Branch |
|---|---|
| `packages/ext-solr/` - Main Apache Solr extension (`ApacheSolrForTypo3\Solr`) | `release-13.2.x` |
| `packages/ext-tika/` - Apache Tika text extraction (`ApacheSolrForTypo3\Tika`) | `release-13.1.x` |
| `packages/ext-solrfal/` - FAL integration (`ApacheSolrForTypo3\Solrfal`) | `release-13.0.x` |
| `packages/ext-solrconsole/` - Query console tool (`ApacheSolrForTypo3\Solrconsole`) | `release-13.0.x` |
| `packages/ext-solrdebugtools/` - Debugging utilities | `release-13.1.x` |

Root `composer.json` references these via path repositories, all versioned as `13.2.99`, so the
add-ons' constraints on EXT:solr resolve.

### TYPO3 Extension Structure (each package)
```
Classes/           # PSR-4 namespaced PHP code
Tests/Unit/        # PHPUnit unit tests
Tests/Integration/ # PHPUnit integration tests (uses TYPO3 Testing Framework)
Configuration/     # TypoScript, TCA, site sets
Resources/         # Templates, icons, language files
Documentation/     # ReST documentation
Build/Test/        # Test configs (UnitTests.xml, IntegrationTests.xml, phpstan.neon)
```

## TYPO3 Core API Reference

When working on `packages/ext-*` code, always look up how to use the TYPO3 Core API in:
- `vendor/typo3/cms-core/Documentation/` - Official documentation
- `vendor/typo3/cms-*/Classes/` - Core implementation examples
- `vendor/typo3/cms-*/Tests/` - Test examples for proper usage

**Porting from `main`:** look at the change on `main`, then check every TYPO3 API it uses
against TYPO3 13.4 in `vendor/typo3/cms-*`. In EXT:solr, ports carry the series in the prefix:
`[TASK:13.2]`, `[BUGFIX:13.2]`.

## Code Standards

- **PHPStan Level 5** - as configured in `packages/ext-solr/Build/Test/phpstan.neon`
- **TYPO3 Coding Standards v0.8.0** - PSR-2 based
- **Rector for TYPO3 13** - Automated code modernization
- **PHP 8.2** - Use strict types and modern features
- **Doc comments:** Never add `@param` or `@return` doc comments when parameter/return types are self-explanatory from the signature. Only add doc comments when additional context is needed (e.g., explaining what values are expected, side effects, or non-obvious behavior).
- **Comments:** Short but informative. If the code says it already, write no comment. When a comment is needed, explain *why*, not *what*, and keep it to one or two lines. Never restate the class or method name (`Class ItemRepository`).
- **Code identifiers in prose are always marked up.** Methods with their parentheses
  (`executePageIndexer()`), classes (`IndexingService`), fields, columns, settings, file paths,
  TypoScript and query fragments (`field:*`). Never leave them as bare words. How to mark them
  up depends on the format:
  - **Markdown and plain text** — commit messages, pull request descriptions, `.md` files,
    answers in chat: single backticks. This is existing house style; the last hundred commits on
    `main` carry over 250 backticked identifiers.
  - **ReST is stricter and wants a role, not plain literals.** Use `:php:` for PHP identifiers,
    classes, methods and namespaces, `:file:` for paths, `:bash:` for shell, `:code:` for
    anything else, and `:ref:` / `:doc:` for cross-references. Reach for ``double backticks``
    only where no role fits. `Documentation/Releases/solr-release-14-0.rst` on `main` is the reference —
    e.g. ``:php:`getTaskParameters()` ``. Note that file is not fully consistent: it also has
    class names in plain ``literals``, which are the older form, not the target.

## Debugging with Xdebug

Opt-in and off by default: `ddev dbgp-proxy on` loads Xdebug, enables DBGp routing and starts
the proxy; `off` reverts all three. Full setup in `Documentation/Xdebug-DBGp.md`. The proxy port
of this branch is `9132`.

```bash
ddev dbgp-proxy on
ddev xdebug-run -k claude vendor/bin/typo3 scheduler:run
ddev dbgp-proxy off
```

Claude Code runs on the host, the MCP server in the web container: `.mcp.json` starts it
through `.ddev/xdebug/xdebug-mcp`, which uses `docker exec -i` (`ddev exec` drops stdin).

Rules that are not discoverable from the code:

* **Debug tests with plain `phpunit`, never `composer tests:solr:*`.** Composer's
  XdebugHandler restarts PHP *without* Xdebug, and the trigger additionally fires on
  `composer`, `paratest` and `phpunit-wrapper` — each opens a DBGp session that blocks
  waiting for commands, so the suite never reaches the test. Use
  `ddev xdebug-run -k claude vendor/bin/phpunit -c packages/ext-solr/Build/Test/IntegrationTests.xml
  --bootstrap=vendor/typo3/testing-framework/Resources/Core/Build/FunctionalTestsBootstrap.php --filter <Test>`;
  the `IntegrationTests.xml` of EXT:solr 13.2.x points its bootstrap to its own `.Build/vendor`.
* **Always `detach` when finished.** After the last breakpoint the session sits at
  `stopping` and the PHP process stays blocked — a web request hangs until then.
* **Remove pending breakpoints.** They live in the MCP server, outlive the session and
  re-arm on the next connection. This is how a "phantom" hang gets reported days later.
* **Leave Xdebug off** (`dbgp-proxy off`) so the project default is restored.
* `get_variable` truncates strings (`"pages"` → `"pa"`); use `evaluate` for real values.
* `list_sessions` can report `starting` while already paused — trust the breakpoint's
  `hitCount`.
* **Web requests route by cookie, and the two destinations use different ones:**
  `XDEBUG_SESSION=claude` for the MCP, `XDEBUG_TRIGGER=PHPSTORM` for the IDE. A pill in the
  frontend and backend top bar switches them, so ask the developer to select `claude` there
  rather than to install a browser extension. `xdebug.idekey` is *not* a fallback: under
  `start_with_request = trigger` a request with neither cookie starts no session at all.
* **An empty proxy log is a diagnosis, not a dead end.** No `Start new server connection`
  means nothing triggered; `Could not find IDE connection` means the client never registered;
  `Init forwarded, start pipe` without a halt means a missing path mapping.
* **Page indexing runs in two processes.** Unlike `main`, EXT:solr 13.2.x renders the page
  through an HTTP request to the frontend (`PageIndexerRequest`). The CLI session of
  `xdebug-run -k claude vendor/bin/typo3 scheduler:run --task=2 --force` ends at that request;
  the PHP-FPM worker that renders the page needs its own trigger.
* **Coverage answers reachability, the debugger answers why.** Never step through code to
  find out whether it is dead — that samples one path per run. Use `xdebug.mode=coverage`
  over a production run and over the suite, and compare. Recipes for both, including call
  breakpoints, logpoints and step filters, are in `Documentation/Xdebug-DBGp.md`.

## Commit Quality Requirements

**MANDATORY: Every change-set MUST pass ALL checks before committing.**

The commands below are as run inside the web container. On the host, prefix each with `ddev` (`ddev composer tests:solr:phpstan`);
the suites need the container's PHP, database and Solr.

### 1. PHPStan (MUST succeed)
```bash
composer tests:solr:phpstan
```

### 2. Unit Tests (MUST succeed)
```bash
composer tests:solr:unit
```
- **Coverage rule:** Each line in newly added methods within `Classes/` must be covered by unit tests
- **Exception:** If too much mocking is required, provide integration tests instead

### 3. Coding Standards (MUST be followed)
```bash
# Check CS (dry-run)
composer t3:standards:fix -- packages/ext-solr --diff --verbose --dry-run --show-progress=none

# Fix CS issues
composer t3:standards:fix -- packages/ext-solr --show-progress=none
```

### 4. Integration Tests (MUST succeed for affected areas)
```bash
# Run tests for associated/affected classes
composer tests:solr:integration -- --filter=<AssociatedClassName>
```

### Verification Workflow
Before any commit, run in this order:
1. `composer tests:solr:phpstan`
2. `composer tests:solr:unit`
3. `composer t3:standards:fix -- packages/ext-solr --show-progress=none`
4. `composer tests:solr:integration -- --filter=<AffectedClass>`

## Git Conventions

**Important:** Never ask to push commits - the developer will always push manually.

Commit message prefixes:
- `[BUGFIX]` - Bug fixes
- `[TASK]` - General tasks/improvements
- `[FEATURE]` - New features
- `[DOCS]` - Documentation changes

Commit messages are short but informative: a subject line, and a body only when the *why*
is not obvious from the diff. Do not narrate the diff or pad with context the reader has.

Branch strategy:
- `main` - Latest development
- `release-X.X.x` - Release maintenance branches

### Pull requests always come from the own fork

In this repository and in every `packages/ext-*` repository, `origin` is the developer's own fork
and `upstream` is the canonical `TYPO3-Solr/*` repository. Check with `git remote -v` first; some
checkouts carry many more remotes.

* **Every change reaches `upstream` through a pull request from the fork.** Push the branch to
  `origin`, then open the pull request against the `upstream` branch. Never push a topic branch to
  `upstream`, and never open a pull request from a branch that lives there.
* **A newly checked out or created branch must track the fork right away**, under its own name,
  no matter where it was created from. The commands are in the next section. Verify with
  `git branch -vv` before handing the branch over: it must show `[origin/<branch>]`.
* **Exception: security work.** Branches for a not yet published security issue go to the private
  fork of its advisory only, never to `origin` or `upstream`, and track that private remote.

### MOST IMPORTANT GIT RULE: never leave a working branch tracking `upstream`

`git checkout -b <local> upstream/<remote>` silently sets `branch.<local>.remote = upstream` and
`branch.<local>.merge = refs/heads/<remote>`. A bare `git push` then writes to the **canonical
TYPO3-Solr repository**, under the *remote* branch's name — so a `--force` on a local topic branch
force-pushes a published release branch. This has already come within seconds of destroying
`release-12.1.x`, and an earlier instance of it rewrote a released `14.0.0` tag and stranded
Packagist on an unreachable commit.

**Immediately after creating a branch from `upstream/*`, repoint it at `origin` under its own
name:**

```bash
git checkout -b epic/my_work upstream/release-12.1.x
git config branch.epic/my_work.remote origin
git config branch.epic/my_work.merge refs/heads/epic/my_work
```

Use `git config` rather than `git branch --set-upstream-to=origin/<name>`, which fails while the
branch does not exist on `origin` yet. Verify before any push:

```bash
git config --get branch.$(git symbolic-ref --short HEAD).remote   # must print: origin
```

Rules that follow from this:

* **`upstream` is push-by-explicit-name only.** Never `git push` relying on tracking; write
  `git push origin HEAD` or `git push upstream <src>:<dst>` so the destination is visible in the
  command.
* **Never force-push a `release-X.X.x` branch, `main`, or a tag on `upstream`** without the
  developer confirming that exact command. Releases are immutable once published, and Packagist
  will not re-point a moved tag.
* `main` and the release branches that `ddev clone` checks out track `upstream` in every
  `packages/ext-*` repository. Treat these checkouts as read-only unless the developer says
  otherwise, and branch off for any change.

## URLs (after `ddev start`)

- Frontend: https://solr-13.2.ddev.site/
- Backend: https://solr-13.2.ddev.site/typo3/ (admin / Password1!)
