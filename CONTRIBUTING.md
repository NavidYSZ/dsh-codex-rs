# Contributing to Aether

A useful first contribution is a reproducible bug report. A small project and
a short sequence of actions often explain more than a full chat transcript.

## Report a problem

Check the [release notes](https://github.com/NavidYSZ/dsh-codex-rs/releases)
and [unreleased changes](CHANGELOG.md#unreleased) first. If you can reproduce
the problem, [open an issue](https://github.com/NavidYSZ/dsh-codex-rs/issues)
with the version or commit, operating system, interface, steps, expected result
and actual result. Reports in English or German are welcome.

Use a sample project. Omit credentials, pairing links, private paths, real
project files and unredacted logs. Keep security-sensitive details out of
public issues.

## Run a focused test

Use the [source build prerequisites](README.md#build-from-source) on Linux
or macOS. From the repository root, run the web orchestration tests.

```sh
cargo test --locked -p dsh-codex --test web_orchestration
```

The [test harness](crates/dsh-codex/tests/web_orchestration.rs) uses a local
mock model, a temporary data directory and a temporary workspace. You do not
need an API key. The first build may download dependencies.

To investigate Stop behavior, start with the test
`stop_cancels_workers_while_the_planner_is_idle`. It waits for a worker to
start, sends a cancellation request and checks that the dependent task never
writes its report.

## Propose a change

- Keep the change focused. Describe the behavior before and after the fix.
- Include a regression test when fixing a bug. For UI changes, show the result
  using sample data. Update both READMEs for user-visible changes.
- Follow the [development notes](AGENTS.md). Use a separate `DSHX_HOME` and
  `DSHX_BROWSER_MOCK_KEYCHAIN=1` for macOS development. Leave `HOME` unchanged.
- List the checks you ran and anything you skipped. The [full checks](README.md#development-and-releases)
  run in [CI](https://github.com/NavidYSZ/dsh-codex-rs/actions/workflows/ci.yml)
  on Linux and macOS. The macOS job also builds the app.
