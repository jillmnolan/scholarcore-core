# ScholarCore Core

**ScholarCore Core** is a curated Visual Studio Code extension pack for the tools I reach for most often across software development, documentation, systems work, and technical research.

It exists for one very practical reason: rebuilding a workstation should not require rebuilding an editor by hand.

## Why this exists

Every so often, a workstation needs a clean reinstall, a migration, or an entirely new beginning. The operating system returns. Visual Studio Code returns. Then comes the dreary little procession of reinstalling extensions one by one.

ScholarCore Core turns that chore into a repeatable setup step.

The goal is simple:

> **Restore a capable, familiar development environment with one installation instead of twenty small acts of remembrance.**

This pack reflects the tooling I consider broadly useful for a modern developer workstation, with an emphasis on practical productivity, readable code, documentation, cross-platform development, and maintainable workflows.

## What you get

Installing ScholarCore Core installs a curated collection of Visual Studio Code extensions selected for general-purpose development and workstation productivity.

The exact list is maintained in [`package.json`](./package.json) and will continue to evolve as the pack is refined.

### Current focus

The 2026 edition is being curated around several broad areas:

- Core developer productivity
- Git and source-control workflows
- Python and scripting support
- Linux and cross-platform development
- Documentation and Markdown tooling
- Data, API, and configuration-file work
- Code quality, formatting, and linting
- Security-conscious development utilities

This repository is still under active construction, so expect the extension list and documentation to change as the first release is prepared.

## Installation

When published to the Visual Studio Marketplace, ScholarCore Core will be installable like any other extension pack.

For local development or testing, clone the repository and use the standard Visual Studio Code extension-development workflow described in [`vsc-extension-quickstart.md`](./vsc-extension-quickstart.md).

You may disable any individual extension after installation if it does not suit a particular workstation or project.

## Philosophy

ScholarCore Core is deliberately curated rather than encyclopedic.

An extension pack can easily become a digital attic: useful things enter, nothing leaves, and six years later one discovers three formatters arguing over the same file.

For that reason, additions should earn their place. Extensions should ideally be:

- actively maintained;
- broadly useful;
- complementary rather than redundant;
- reputable and reasonably trustworthy;
- useful across more than one narrow project where possible.

The aim is not to install everything. The aim is to install a dependable foundation.

## Recommended theme

I remain fond of [**Chromodynamics Theme**](https://marketplace.visualstudio.com/items?itemName=magicstack.Chromodynamics) from [**MagicStack**](https://github.com/MagicStack), particularly alongside [**MagicPython**](https://github.com/MagicStack/MagicPython).

The theme is a recommendation only and is not required to use ScholarCore Core.

## Part of the ScholarCore workstation family

ScholarCore Core is intended to serve as the common foundation for a broader family of purpose-built Visual Studio Code extension packs.

Planned companion packs include specialized collections for areas such as data work, infrastructure, legacy systems, and technical publishing.

The organizing principle is simple: **install the common foundation once, then add the specialist tools that match the role of the workstation.**

## Suggestions and issues

Suggestions are welcome. If there is an extension you believe belongs in the pack—or one already included that deserves reconsideration—please open an issue in the [**Issues section**](https://github.com/jillmnolan/scholarcore-core/issues).

Thoughtful recommendations are especially useful when they explain what problem the extension solves and why it improves the pack without duplicating existing functionality.

## Development status

ScholarCore Core is currently a **2026 work in progress**.

The extension inventory, documentation, packaging, and release metadata are still being refined. Until the first formal release, the repository should be considered pre-release software.

See [`CHANGELOG.md`](./CHANGELOG.md) for release notes and development milestones.

## Attribution

My thanks to the developers and maintainers of every extension included in this pack. Extension packs are small things built upon a very large commons of other people's engineering, documentation, testing, and maintenance.

ScholarCore Core merely curates that work; the credit for the underlying tools belongs to their respective authors.

## Disclaimer

ScholarCore Core is an independent passion project intended to make developer-workstation setup faster and more reproducible. Inclusion of an extension does not imply affiliation with or endorsement by its developer, publisher, Microsoft, or the Visual Studio Code project.

Evaluate extensions according to the security, privacy, licensing, and operational requirements of your own environment.

---

**Build the workstation once. Rebuild it without ceremony.**
