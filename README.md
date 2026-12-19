# bobh-scoop-bucket

[![Tests](https://github.com/BobH-Official/bobh-scoop-bucket/actions/workflows/ci.yml/badge.svg)](https://github.com/BobH-Official/bobh-scoop-bucket/actions/workflows/ci.yml)
[![Excavator](https://github.com/BobH-Official/bobh-scoop-bucket/actions/workflows/excavator.yml/badge.svg)](https://github.com/BobH-Official/bobh-scoop-bucket/actions/workflows/excavator.yml)

A personal [Scoop](https://scoop.sh) bucket for Windows.

## Install

```pwsh
scoop bucket add bobh-scoop-bucket https://github.com/BobH-Official/bobh-scoop-bucket
scoop install bobh-scoop-bucket/<manifest>
```

## Available manifests

| Manifest | Description |
| --- | --- |
| [`astra-gate`](bucket/astra-gate.json) | Local AI gateway that relays requests between AI clients and providers, with protocol conversion, usage billing and privacy guardrails. |
| [`bun-canary`](bucket/bun-canary.json) | Incredibly fast JavaScript runtime, bundler, transpiler and package manager - all in one. |
| [`folia`](bucket/folia.json) | A native, source-faithful Markdown reader and editor for Windows, with LaTeX, Mermaid diagrams and AI chat. |
| [`google-chrome-for-testing`](bucket/google-chrome-for-testing.json) | Google Chrome for Testing, a new Chrome flavor that specifically targets web app testing and automation use cases. |
| [`leafmark`](bucket/leafmark.json) | A lightweight native WYSIWYG Markdown editor with workspaces, source mode and HTML/PDF export. |
| [`markion`](bucket/markion.json) | A fast, native Markdown editor built with Rust and GPUI, with visual editing, local files and multi-format export. |
| [`mangodisk`](bucket/mangodisk.json) | Safety-first disk cleaner and storage analyzer with privacy, uninstall and system-monitoring tools. |
| [`moeka`](bucket/moeka.json) | A native, local-first Markdown editor built with Rust and GPUI, with tabs, session restore and PDF/PNG export. |
| [`muo`](bucket/muo.json) | A native Markdown reader that sizes type to your screen and viewing distance and holds lines at 72 characters. |
| [`nomo-mygo`](bucket/nomo-mygo.json) | Nomo Scholar, a local-first Markdown, LaTeX and Typst editor rewritten in Go with MyGo. |
| [`reims-go`](bucket/reims-go.json) | Portable Windows app for creating and running GPU-accelerated macOS virtual machines through Reims vGPU. |
| [`reims-go-arm`](bucket/reims-go-arm.json) | ARM64 preview build of Reims-Go for running ARM macOS guests on Windows x64. |
| [`reims-go-beta`](bucket/reims-go-beta.json) | Alpha prerelease channel of Reims-Go, a portable Windows app for GPU-accelerated macOS virtual machines. |
| [`reims-manager`](bucket/reims-manager.json) | Native Windows 11 Fluent manager for creating, configuring and running macOS virtual machines on a Reims-enabled QEMU engine. |
| [`supermd`](bucket/supermd.json) | A native, GPU-rendered Markdown editor with hybrid WYSIWYG editing, wiki links, graph view and WebAssembly plugins. |
| [`tachyon`](bucket/tachyon.json) | A fast native Markdown editor with inline WYSIWYG, plain-text mode and sticky notes. |
| [`velotype`](bucket/velotype.json) | A high-performance native Markdown editor built with Rust and GPUI. |

## Uninstall

```pwsh
scoop uninstall <manifest>
scoop bucket rm bobh-scoop-bucket
```

## Contributing

Issues and pull requests are welcome. To add a new manifest or update an
existing one, please read the [Contributing
Guide](https://github.com/ScoopInstaller/.github/blob/main/.github/CONTRIBUTING.md)
and [App Manifests](https://github.com/ScoopInstaller/Scoop/wiki/App-Manifests)
wiki page.
