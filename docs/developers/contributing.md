---
title: Contributing
description: How to contribute to RomM and its documentation
---

# Contributing to the documentation

Thank you for considering contributing to the documentation. The guidelines below cover how to get started.

**If you're looking to implement a large feature or make significant changes to the project, it's best to open an issue first and join the Discord to discuss your ideas with the maintainers.**

## Contributing code to RomM

First-time contributors to [`rommapp/romm`](https://github.com/rommapp/romm) need a vouch before they open a pull request. Open a [vouch request](https://github.com/rommapp/romm/issues/new?template=vouch_request.yml) describing what you want to change, why, and your experience as a developer, written in your own words. When a maintainer approves it with a `!vouch` comment, your username is added to `.github/VOUCHED.td` through a pull request, and you can open pull requests once that merges. Pull requests from authors who aren't vouched are closed automatically, while members of the RomM organization, repository collaborators and bots don't need a vouch.

Contributors who repeatedly break the rules or submit low-quality work are denounced, which adds them to the same public list and closes their future pull requests and issues automatically. Read the [Contributing Guide](https://github.com/rommapp/romm/blob/master/CONTRIBUTING.md) and the [AI Usage Policy](https://github.com/rommapp/romm/blob/master/AI_POLICY.md) before you start, and see [Development Setup](development-setup.md) to get a local environment running.

## Code of Conduct

Please note that this project adheres to the Contributor Covenant [code of conduct](https://github.com/rommapp/.github/blob/main/CODE_OF_CONDUCT.md). By participating in this project, you are expected to uphold this code.

## Setting up the linter

We use [Trunk](https://trunk.io) for linting, which combines multiple linters with sensible defaults and a single configuration file. You'll need to install the Trunk CLI to use it.

### Install the Trunk CLI

```sh
curl https://get.trunk.io -fsSL | bash
```

For alternative installation methods, see the [Trunk CLI install guide](https://docs.trunk.io/check/usage#install-the-cli). On commit, the linter will run automatically. To run it manually, use the following commands:

```sh
trunk fmt
trunk check
```

## Building the documentation

We use `uv` to build the documentation. To install it, run:

```sh
curl -LsSf https://astral.sh/uv/install.sh | sh
```

And activate it:

```sh
uv venv
source .venv/bin/activate
```

Then install python and the required dependencies:

```sh
uv python install
uv sync --all-extras --dev
```

Finally run the following command to serve the documentation from a local server:

```sh
uv run mkdocs serve [-a ip:port] --livereload
```

## Deploy

We use [mike](https://github.com/jimporter/mike) to build and deploy documentation versions. To deploy a version manually, update and push that version (or a new one, if you're creating a new version) with the following command:

```sh
uv run mike deploy --push --update-aliases <version> [alias]
```

This updates the `gh-pages` branch and automatically deploys the updated version to <https://docs.romm.app>.

## Pull Request Guidelines

- Make sure your code follows the project's coding standards.
- Test your changes locally before opening a pull request.
- Update the documentation if necessary.
- Ensure all existing tests pass, and add new tests for new functionality.
- Use clear and descriptive titles and descriptions for your pull requests.

## Issue Reporting

If you encounter any bugs or have suggestions for improvements, please [create an issue](https://github.com/rommapp/docs/issues) on GitHub. Provide as much detail as possible, including steps to reproduce the issue if applicable.

## Licensing

By contributing to the documentation, you agree that your contributions will be licensed under the project's [LICENSE](https://github.com/rommapp/docs/blob/main/LICENSE).
