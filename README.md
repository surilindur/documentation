<p align="center">
  <img src="docs/images/idsm.svg" width="150" alt="IDSM">
</p>

<p align="center">
  <strong>Documentation</strong>
</p>

<p align="center">
  <a href="https://github.com/surilindur/documentation/actions/workflows/ci.yml"><img alt="Workflow: CI" src=https://github.com/surilindur/documentation/actions/workflows/ci.yml/badge.svg?branch=main"></a>
  <a href="https://www.typescriptlang.org/"><img alt="TypeScript" src="https://img.shields.io/badge/%3C%2F%3E-TypeScript-%230074c1.svg"></a>
  <a href="https://opensource.org/licenses/AGPL-3.0"><img alt="License: AGPL-3.0" src="https://img.shields.io/badge/License-AGPL%203.0-%23663366.svg"></a>
</p>

The Integrated Database of Small Molecules (IDSM) [documentation](https://idsm.elixir-czech.cz/docs/),
developed and maintained at [IOCB Prague](https://www.uochb.cz/)
as part of the [ELIXIR Czech](https://www.elixir-czech.cz/) infrastructure
to support life-sciences research.

**This is a prototype reimplementation. For the current production version, see https://github.com/idsm-src/website.**

## Development Setup

This repository contains the files necessary for opening it with
[Visual Studio Code Dev Containers](https://code.visualstudio.com/docs/devcontainers/containers).
Using development containers helps ensure the required dependencies and extensions are all present,
without having to make modifications to the host system.

After opening the repository in the container, install the dependencies:

```bash
uv sync --locked
```

The documentation is made with [zensical](https://github.com/zensical/zensical),
and can be previewed after installation with:

```bash
zensical serve --dev-addr 0.0.0.0:8100
```

Static version can be built with:

```bash
zensical build --clean --strict
```

The static version can then be deployed.

## Issues

Please feel free to report any issues on the GitHub issue tracker.

## License

This code is copyrighted by [IOCB Prague](https://www.uochb.cz/)
and released under the [AGPL-3.0](http://opensource.org/licenses/AGPL-3.0).
