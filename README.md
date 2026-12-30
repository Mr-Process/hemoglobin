<div align="center">

<img src="docs/banner.svg" alt="hemoglobin — A four-leaf Merkle tree, root and proofs." width="100%">

[![version](https://img.shields.io/badge/version-0.1.0-ef4444?style=flat-square)](CHANGELOG.md)
[![license](https://img.shields.io/badge/license-MIT-ef4444?style=flat-square)](LICENSE)
[![language](https://img.shields.io/badge/language-Blood-ef4444?style=flat-square)](https://github.com/anomalyco/blood)
[![tests](https://img.shields.io/badge/tests-passing-2ea043?style=flat-square)](#tests)
[![site](https://img.shields.io/badge/site-novaterraventures.digital-ef4444?style=flat-square)](https://novaterraventures.digital/hemoglobin/)

**A four-leaf Merkle tree, root and proofs.**

Site: https://novaterraventures.digital/hemoglobin/

[What it does](#what-it-does) · [Build and run](#build-and-run) · [Usage](#usage) · [Tests](#tests) · [License](#license)

</div>

Builds a SHA-256 Merkle tree over four leaves and prints the root, the size and a proof for every leaf.

![hemoglobin running in a terminal](docs/screenshot.png)

## What it does

- `explore()` pushes four leaves into `merkle.Builder`, finishes the tree, and reads the root.
- For each leaf it fetches a proof and prints its sibling count.
- Tests check the root line, the size, and that a proof verifies.

## Build and run

Requires Blood 0.0.26 or newer.

```sh
export PATH="$HOME/.blood/bin:$PATH"
blood check
blood test
blood build
```

## Usage

```sh
$ ./blood_merkleexplorer
root 42fc54eeb6352f90cc81fdd5791292cca3974a168208b395b06a76240b24884d
size 4
leaf 0: 2 siblings
```

## Tests

Run on 2026-12-30 with Blood 0.0.26 on macOS arm64:

```sh
$ blood check
ok: check
```

blood test: `ok listed=0 picked=2 executed=0 passed=2 failed=0 skipped=0 refused=0 cached=2`

## Originality

First Blood explorer that prints a Merkle root and a proof for every leaf in one run.

## Project layout

| Path | What it is |
| --- | --- |
| `main.blood` | Source |
| `package.blood` | Package manifest |
| `package.lock` | Lock file |
| `docs/screenshot.png` | Captured run |
| `docs/banner.svg` | Banner |
| `docs/logo.svg` | Mark |
| `VERSION` | Version |
| `CHANGELOG.md` | History |
| `LICENSE` | MIT licence |

## Getting help and contributing

- **Issues and questions:** open an [issue](https://github.com/Mr-Process/hemoglobin/issues).
- **Contributing:** fork the repo, work on a branch, run `blood check` and `blood test`, and open a pull request.
- **Maintainer:** NovaTerra Ventures LLC ([Mr-Process](https://github.com/Mr-Process)).
- **Status:** v0.1.0, built on Blood 0.0.26. Blood is pre-alpha, so expect the language to move before 1.0.

## License

Copyright © 2026 NovaTerra Ventures LLC. Released under the [MIT License](LICENSE).

## About Blood

[Blood](https://github.com/anomalyco/blood) is a general-purpose language that compiles to native code and WebAssembly, with compile-time ownership checking, structured concurrency and built-in testing. Blood is early pre-alpha and changes before 1.0.

Install it, then check this project:

```sh
curl -fsSL https://blood-lang.org/install.sh | sh
export PATH="$HOME/.blood/bin:$PATH"
blood check
blood test
```
