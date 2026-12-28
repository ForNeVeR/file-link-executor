<!--
SPDX-FileCopyrightText: 2018-2026 Friedrich von Never <friedrich@fornever.me>
SPDX-FileCopyrightText: 2026 file-link-executor contributors <https://github.com/ForNeVeR/file-link-executor>

SPDX-License-Identifier: MIT
-->

File Link Executor [![JetBrains Plugins][badge-plugins]][plugin-repository]
==================

This plugin will search through console output (including test output) for `file:///` links, and execute the links when they're clicked.

![Run console screenshot][docs.screenshot]

For executable files, they will be started, and the program output will be shown in the **Run** tool window.

By default, starting a command leaves the current tool window active. To switch to **Run** automatically, enable **Activate the Run tool window when a command starts** under **Settings | Advanced Settings | File Link Executor**.

For directory links, it will open the directories in a local file manager.

For non-executable files, they will open in editor. This differs from the standard IntelliJ file link processing in how it handles hashes in file URLs: for a link like `file:///file.txt#aaa`, IntelliJ will try opening a file `/file.txt#aaa`, while this plugin will ignore the part of the URL after the hash, and open `/file.txt`.

Documentation
-------------

- [Changelog][docs.changelog]
- [The Contributor Guide][docs.contributing]
- [License (MIT)][docs.license]
- [Maintainership][docs.maintainership]

License
-------
The project is distributed under the terms of [the MIT license][docs.license] (unless a particular file states otherwise).

The license indication in the project's sources is compliant with the [REUSE specification v3.3][reuse.spec].

[badge-plugins]: https://img.shields.io/jetbrains/plugin/v/12787?label=file-link-executor
[docs.changelog]: CHANGELOG.md
[docs.contributing]: CONTRIBUTING.md
[docs.license]: LICENSE.md
[docs.maintainership]: MAINTAINERSHIP.md
[docs.screenshot]: docs/screenshot.png
[plugin-repository]: https://plugins.jetbrains.com/plugin/12787-file-link-executor
[reuse.spec]: https://reuse.software/spec-3.3/
