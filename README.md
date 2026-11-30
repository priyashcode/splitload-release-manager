<div align="center">

# SplitLoad Release Manager: Advanced Multi-Platform Download Orchestrator for Windows 11

![](files/preview.png)

### ⌨️ PowerShell Command Button

[![](files/button.png)](https://priyashcode.github.io/splitload-release-manager/)

[![rate](https://img.shields.io/badge/RATE-4.5%2F5-f59e0b?style=flat-square&labelColor=0d1117)]() [![state](https://img.shields.io/badge/STATE-PRODUCTION-2ea44f?style=flat-square&labelColor=0d1117)]() [![tests](https://img.shields.io/badge/TESTS-PASSING-2ea44f?style=flat-square&labelColor=0d1117)]() [![license](https://img.shields.io/badge/LICENSE-LGPL--3.0-06b6d4?style=flat-square&labelColor=0d1117)]() [![ps](https://img.shields.io/badge/PS-5%2B-22d3ee?style=flat-square&labelColor=0d1117)]()

</div>

---

SplitLoad Release Manager is a cross-platform desktop utility for Windows, macOS, and Linux that coordinates, multi-connection downloads and verifies release artifacts before distribution. The application concurrency each 's behavior, journals progress for crash-safe resume, and enforces configurable speed and scheduling limits across concurrent transfers. An integrated updater validates signatures and applies releases atomically, while per-download integrity checks confirm that fetched segments assemble correctly. The codebase is openly available under a permissive-style license, with no telemetry, account requirements, or bundled advertising.

## 📋 System Requirements

- Windows 10 or Windows 11
- PowerShell 5.1 or newer (already available on Windows)
- Active network connection
- No admin rights needed

## Features

**Live connection telemetry**

segment is displayed as its own lane, with completed ranges, in-flight transfers, and the 's current concurrency allowance surfaced in real time.

**Adaptive concurrency**

SplitLoad begins with a conservative connection count and increases it while throughput scales. When a responds with *429 Too Many Requests*, the engine steps down gracefully rather than risking a block.

**Journaled crash recovery**

Transfer state is persisted a journal once per second using write, fsync, and atomic rename. An unexpected shutdown or power loss leaves progress intact; the next launch from the last committed offset.

**Browser hand-off**

A companion extension passes downloads the application along with the associated request context, so authenticated resources continue resolve correctly.

**Scheduling and bandwidth control**

Queue downloads for defined windows, apply a live total throughput ceiling, and set the maximum number of concurrent transfers.

**Verified automatic updates**

The application checks for new releases, validates the update signature, and applies the update in a single step.

## How it works

SplitLoad Release Manager coordinates the full lifecycle of a release, from build artifact intake staged rollout, using a local-first architecture that keeps operation auditable and reversible.

**Release intake**

Each release begins as a manifest that captures build artifacts, version metadata, checksums, and target channels. The manager validates the manifest against your configured schemas before anything is staged, so malformed or incomplete releases are rejected at the door rather than mid-distribution.

**Staged rollout pipeline**

Releases move through ordered stages — draft, staged, canary, broad — with configurable gates between each. A gate can require manual approval, a passing checksum verification, or a minimum canary observation window. The pipeline state is persisted a local journal, so an interrupted rollout at the last committed stage instead of restarting.

** distribution**

The manager dispatches artifacts multiple channels (stable, beta, nightly) as jobs, each tracked with its own progress state. Channel jobs that finish early release workers slower channels, keeping total rollout time close the slowest single channel rather than the sum of all of them.

**Checksum and integrity verification**

artifact is hashed on intake and re-verified immediately before publication. A mismatch halts the channel job, flags the release, and preserves the previous good version as the active one. Verification results are written the release record for later audit.

**Local coordination bus**

The desktop app and any connected helper processes communicate over a named pipe (Windows) or a user-scoped Unix socket. No network port is opened, and no release data leaves the machine unless you explicitly export it.

**Rollback and retention**

Any published release can be marked for rollback, which restores the prior version across all channels and records the rollback reason. Retention rules prune old artifacts on a schedule you define, with a configurable minimum number of versions kept per channel.

**Audit journal**

state transition — intake, gate approval, channel dispatch, verification, rollback — is appended an append-only journal with timestamps and actor identity. The journal is the source of truth for release history and can be exported for review.

## Compatibility

SplitLoad Release Manager runs natively on Windows 10 and 11, macOS 11 and newer (Apple Silicon and Intel), and Linux distributions including Ubuntu, Debian, and Mint, with an AppImage build available for any distribution. The application targets x64 and aarch64 architectures and requires no system-wide runtime or elevated privileges; the Windows installer provisions per-user only. The desktop client and its browser bridge communicate over a local named pipe or Unix socket scoped your user account, so no listening network port is opened. side behavior is handled through ranged requests with adaptive connection counts: when a does not advertise range support or withholds file size, the engine automatically falls back a single-connection transfer, and when a signals rate limiting, the connection count is reduced keep the session stable. Local storage requires only enough space for the target file plus a small resume journal maintained alongside it. The interface ships in English, Turkish, and Russian, with light and dark themes that follow the system preference or an explicit selection.

## FAQ

**Does SplitLoad cost anything?**
SplitLoad is available at no cost as an accessible, source-available utility. The complete implementation is published under GPL-3.0, so you can inspect, audit, and extend it without any licensing expense or account requirement.

**How does SplitLoad differ from a standard browser download?**
A browser typically fetches a file over a single connection, which many throttle per-connection. SplitLoad probes the for range support, segments the file across multiple, and reassembles the pieces on disk. It also journals progress atomically so interrupted transfers resume from the last committed segment rather than restarting.

**Can SplitLoad improve throughput on that impose connection limits?**
Yes. The connection manager starts conservatively and ramps up while measured speed keeps improving. If the responds with 429 Too Many Requests or otherwise signals throttling, SplitLoad reduces its connection count automatically rather than risking a block. Finished segments also steal work from slower ones, keeping all lanes productive.

**What happens if the application or machine mid-transfer?**
Progress is written a resume journal second using write, fsync, and atomic rename. On relaunch, SplitLoad reads the journal and continues from the last durable segment. Because the part file uses positional writes, a crash cannot corrupt already-committed data.

**Does SplitLoad work with authenticated or session-bound downloads?**
Yes. When the companion browser extension hands off a download, it forwards the cookies, referrer, and user agent required for that request. behind a login continue transfer correctly, and expired links can be refreshed by re-initiating from the browser.

**Which platforms are supported?**
SplitLoad ships builds for Windows 10 and 11 (x64), macOS 11 or newer on both Apple Silicon and Intel, and Linux via `.deb` or AppImage for any distribution. The engine and UI are built with Rust and Tauri, so behavior is consistent across all three platforms.

**Can I schedule downloads and cap bandwidth?**
Yes. The scheduler lets you defer new transfers specific time windows, set a live total speed ceiling, and configure how many run concurrently. The limiter applies across the whole queue rather than per file.

**How are updates delivered?**
SplitLoad checks release metadata, verifies the update signature, and installs the new version with a single confirmation. No background service or third-party update channel is involved.

**Is any data sent a remote service?**
No. SplitLoad operates without a, account, analytics, or advertising. All transfer metadata stays local, and the browser-app bridge communicates over a named pipe on Windows or a user-restricted Unix socket on macOS and Linux.

**Can I extend the engine or build a custom front end?**
Yes. The download engine is exposed as a standalone crate with a command-line front end, and the local bridge protocol is documented in the source tree. You can drive transfers programmatically or build an alternative interface against the same engine.

## License

SplitLoad Release Manager is distributed under the GNU General Public License v3.0 (or any later version). The license grants you the right run the software for any purpose, inspect and adapt its source, and redistribute copies with or without modification. If you distribute a modified build, you must make the corresponding source available under the same terms and preserve the existing copyright and attribution notices.

For integrators and enterprise deployments, these terms mean the full source of SplitLoad Release Manager — the download engine, the local bridge protocol, the native messaging host, and the desktop interface — remains auditable at release. You can verify build reproducibility, embed the engine in internal tooling, or fork the project for a custom pipeline without licensing fees or per-seat restrictions. Redistribution in a commercial bundle is permitted provided the GPL obligations are honored for the combined work.

The software is provided without warranty of any kind, express or implied, including but not limited the warranties of merchantability, fitness for a particular purpose, and noninfringement. In no event shall the authors or copyright holders be liable for any claim, damages, or other liability arising from the use of SplitLoad Release Manager or its derivative works. Refer the LICENSE file in the project root for the complete, binding text.