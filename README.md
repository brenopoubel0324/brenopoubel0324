![Breno Poubel. Software engineering and applied AI for Windows, Android and Wear OS.](art/banner.png)

I built Python and FastAPI services that connected WhatsApp conversations to CRM systems and tracked message delivery. I also worked directly with customers implementing B2B SaaS.

**[Try the Decision Lab](https://brenopoubel0324.github.io/agent-engineering-playbook/)** · [Apps](#independent-apps) · [Code and tests](#code-and-tests) · [Experiments](#experimental-lab) · [LinkedIn](https://www.linkedin.com/in/breno-poubel-20520021b/)

## When an agent replies late

A request times out after five seconds. The reply arrives a second later. Should the agent send the request again?

![After a five-second timeout, the reply arrives at six seconds. The agent recovers one result without sending again.](art/flow.png)

The simulation matches the late reply to the original request and keeps one result for review. [Change the outcome](https://brenopoubel0324.github.io/agent-engineering-playbook/) · [Python](https://github.com/brenopoubel0324/agent-engineering-playbook/blob/main/demo/decisions.py) · [Tests](https://github.com/brenopoubel0324/agent-engineering-playbook/blob/main/demo/tests/test_decisions.py)

## Independent apps

[Windows](#windows) · [Android](#android) · [Wear OS](#wear-os)

### Windows

**[DiskMargin](https://github.com/brenopoubel0324/windows-disk-space-playbook/tree/9db7d5e45d48696f49dac0342152a877855f1326/diskmargin)** · Desktop preview. Track free space, archive changed blocks to an Android tablet and verify files on restore. Recovery requires the local catalog and Windows user profile.

![DiskMargin sample data for May 1–8. May 4 has no reading. May 8 has 85.45 GiB free.](art/disk.png)

*Illustrated SSD history. The dash on May 4 marks a missing reading.*

**Adaptive Eye Comfort Shield** · Private alpha. Schedule warmer screen colors and restore the original display. No public installer yet.

### Android

![Media Actions playback widget. Simulations show Talos charging at about 7.8 W and the Atlas Freezer feature.](art/android.png)

*Widget preview · Talos and Atlas simulations.*

- **[Media Actions](https://github.com/brenopoubel0324/media-actions-for-routines-app)** · Control playback from Samsung Routines or widgets. [Stable release](https://github.com/brenopoubel0324/media-actions-for-routines-app/releases/tag/v0.36).
- **Talos Battery Control** · Check whether charging actually paused. [Compatibility and test builds](https://github.com/brenopoubel0324/TalosBatteryControl-Releases).
- **Atlas Control** · See which apps need review after an interrupted batch. [Design walkthrough](https://github.com/brenopoubel0324/atlas-control-app).
- **[Finder to Google](https://github.com/brenopoubel0324/finder-to-google)** · Route supported searches and preserve the original URL. [Release candidate](https://github.com/brenopoubel0324/finder-to-google/releases/tag/v1.1.0-rc.5) · [Kotlin tests](https://github.com/brenopoubel0324/finder-to-google/blob/main/app/src/test/java/br/com/findertogoogle/routing/LinkRouterIntegrationTest.kt).

### Wear OS

**[WatchReserve](https://github.com/brenopoubel0324/watchreserve-app)** · Open Samsung’s Watch only confirmation from your wrist. [Test build](https://github.com/brenopoubel0324/watchreserve-app/releases/tag/v0.2.2) · [Watch8 results](https://github.com/brenopoubel0324/watchreserve-app/blob/main/COMPATIBILITY.md).

<p align="center"><img src="art/watchreserve-detail.svg" width="180" alt="WatchReserve in a Wear OS emulator showing the Watch only shortcut."><br><em>WatchReserve · Emulator detail. Shortcut tested separately on Galaxy Watch8.</em></p>

[Media Actions for Wear OS](https://github.com/brenopoubel0324/media-actions-for-routines-app/releases/tag/wear-v0.9-experimental) is an experimental companion.

## Code and tests

**[Agent Engineering Playbook](https://github.com/brenopoubel0324/agent-engineering-playbook)** · A test passed on an older build. Can we reuse the result? [Compare three reviews](https://github.com/brenopoubel0324/agent-engineering-playbook/blob/main/demo/evaluations.md) · [Decision flow](https://github.com/brenopoubel0324/agent-engineering-playbook/blob/main/orchestration.md).

**Keeping test evidence.** I wrote a Python tool to store identical report files once per run. In a replay of two Talos CI runs, I restored **4,055 files** and verified their hashes. Combined ZIP size fell from **142.8 to 79.4 MiB** in that sample. [Method and results by run](test-evidence.md).

**DiskMargin** · [C# storage logic](https://github.com/brenopoubel0324/windows-disk-space-playbook/tree/9db7d5e45d48696f49dac0342152a877855f1326/diskmargin/Core) · [Archive and recovery tests](https://github.com/brenopoubel0324/windows-disk-space-playbook/tree/9db7d5e45d48696f49dac0342152a877855f1326/diskmargin/Tests).

## Tools and libraries

- [Windows Disk Space Playbook](https://github.com/brenopoubel0324/windows-disk-space-playbook) · Check build capacity with PowerShell.
- [Android Storage Organizer](https://github.com/brenopoubel0324/android-storage-organizer) · Inventory files with Python in Termux.
- [Apoio Apps](https://github.com/brenopoubel0324/apoio-apps) · Filter optional support links by distribution channel.
- [Android ADB QoL](https://github.com/brenopoubel0324/android-adb-qol) · Review device settings with an agent. Guides in Portuguese.

## Experimental lab

[TabCapture Lab](https://github.com/brenopoubel0324/TabCapture-Lab) tests audio sources separately. Two-way call capture remains unverified. [WatchReserve Bridge](https://github.com/brenopoubel0324/WatchReserve-Bridge) adapts Shevery for round watch screens.

**Private research.** Synapse runs inference across three processes on one machine. Multi-device execution remains unverified. Knowledge Engine turns reviewed excerpts into searchable notes.

[Contact me on LinkedIn](https://www.linkedin.com/in/breno-poubel-20520021b/) · [Engineering field notes](https://github.com/brenopoubel0324/agent-engineering-playbook/blob/main/field-notes.md)
