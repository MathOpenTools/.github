# Contributing to MathOpenTools

Bug reports, ideas and pull requests are welcome. This guide applies to
every repository of MathOpenTools that has no `CONTRIBUTING.md` of its
own.

## Reporting a bug

Open an issue in the repository of the project with the **Bug report**
template. The most helpful report has:

- the smallest example that shows the problem;
- what it printed and what you expected;
- the versions of the package, the language and the operating system.

For a wrong mathematical value, say where the expected value comes from
(PARI/GP, the OEIS, a reference). Report a security problem in private,
as the [security policy](SECURITY.md) explains.

## Making a change

1. For anything larger than a fix, open an issue first, so we can agree
   on the design.
2. Fork the repository, work on a branch and keep each pull request to
   one topic.
3. Add tests for new behaviour, and match the style of the code around
   your change.
4. Run the checks: `make check` where the repository has a `Makefile`;
   otherwise, the commands of its workflows in `.github/workflows/`.
5. Add a line to `CHANGELOG.md` or `NEWS.md`, under the unreleased
   version, if users will notice the change.
6. Write code, documentation and commit messages in English. Commit
   messages follow
   [Conventional Commits](https://www.conventionalcommits.org/).

Contributions are published under the licence of the repository. The
[code of conduct](CODE_OF_CONDUCT.md) applies to everyone.
