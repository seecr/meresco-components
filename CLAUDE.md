# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

"Meresco Components" (`meresco.components`, Python 3, GPLv2): reusable components for building search engines, repositories and archives on top of Meresco Core. It is packaged as a Debian package (`python3-meresco-components`); runtime dependencies are listed in `deps.txt` and test dependencies in `test-deps.txt`, in Debian version-constraint format. There is no pyproject/venv: dependencies (meresco-core, meresco-xml, weightless-core, cqlparser, seecr-test, ...) come from system packages or sibling checkouts.

## Commands

Run the tests from inside `test/` (the tests use relative imports such as `from testhelpers import ...`; do not run them as root):

```sh
cd test
./alltests.sh                                   # all tests
./alltests.sh RssTest                           # one TestCase class
./alltests.sh RssTest.testSomething             # one test method
```

`alltests.sh` sets `PYTHONPATH=.`, `TESTMODE=true` and `WEIGHTLESS_COMPOSE_TEST=PYTHON`, then runs `_alltests.py` with `unittest.main`. `_alltests.py` uses `seecrdeps.includeParentAndDeps` to put the repo root (and deps checkouts) on the path.

**New test classes must be imported explicitly in `test/_alltests.py`**, otherwise they are not run. This includes tests in subdirectories (`from _http.deproxytest import DeproxyTest`, `from sru.srwtest import SrwTest`, ...).

`./testsetup.sh` (repo root) tests the installed form: it runs `setup.py install` into `tmp/`, strips `#DO_NOT_DISTRIBUTE` lines, rewrites `usrSharePath`, and runs the tests there. It needs `/usr/share/seecr-tools`.

Lint: `flake8` (config in `.flake8`, max line length 90).

## Architecture

- Every component is a `meresco.core.Observable`. Components are wired together into a tree (DNA) with `be(...)` in the applications that use this library; a component forwards messages to its observers with `self.call.x(...)`, `self.do.x(...)`, `yield self.all.x(...)` and `response = yield self.any.x(...)`. The `all`/`any` variants are generators (weightless compose). Generic routing components implement `any_unknown`/`all_unknown`/`call_unknown`/`do_unknown` and raise `DeclineMessage` to pass (see `filtermessages.py`).
- HTTP handlers are generators that yield the raw HTTP response (status line, headers, body) as strings; tests usually check this with `asString(...)` or `consume(...)`. Helpers for building responses are in `meresco/components/http/utils.py`.
- Main subpackages: `http` (server, handlers, filters, auth, sessions, static files, deproxy, ipfilter), `sru` (SRU/SRW handling and update client), `cql` (CQL query rewriting), `drilldown`, `log` (query/request logging), `json`, `search`, `autocomplete`, `suggestion`, `numeric`, `xml_generic`, `web`. Commonly used classes are re-exported from the package `__init__.py`.
- Package data lives in `usr-share/` (installed to `/usr/share/meresco-components`). Code locates it via `usrSharePath` in `meresco/components/__init__.py`; in a checkout the `#DO_NOT_DISTRIBUTE` lines point it at `usr-share/` instead.
- `meresco/__init__.py` is a namespace package (`extend_path`) shared with other meresco packages, so it is not shipped.

## Conventions

- Lines ending in `#DO_NOT_DISTRIBUTE` are removed when the package is built; use them for checkout-only code (path setup and the like).
- Tests use `seecr.test.SeecrTestCase` (provides `self.tempdir`) and `CallTrace` mocks as observers to check which messages a component sends.
- Source files carry a license header managed by `seecr-license` according to `doc/license.conf`.
- Commit messages start with the author's initials, e.g. `TJ: ...`.
