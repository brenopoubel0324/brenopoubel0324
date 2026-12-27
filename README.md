# Breno Poubel

I developed conversational AI agents for customer support. I built backend services in Python and FastAPI to connect WhatsApp conversations to CRM systems and track message delivery.

**If a request times out, is it safe to retry?** That question got me interested in how to verify what a system actually did.

[Connect with me on LinkedIn](https://www.linkedin.com/in/breno-poubel-20520021b/) about backend development, applied AI or automation.

![Backend and automation. APIs, integrations, and Android tools.](github-assets/banner-en.png)

[Engineering decisions](#engineering-decisions-in-my-personal-projects) · [Featured projects](#featured-projects) · [Atlas and Talos](#android-systems-and-device-engineering) · [App previews](#app-previews)

## Engineering decisions in my personal projects

I decide what to build and how to tell whether it works. When I use AI agents, I [split implementation and review](https://github.com/brenopoubel0324/agent-engineering-playbook/blob/main/orchestration.md), check the results and decide what to release. My [field notes](https://github.com/brenopoubel0324/agent-engineering-playbook/blob/main/field-notes.md) show what happens when a passing test belongs to an older build.

| Question | Evidence |
| --- | --- |
| Can an agent tell when a passing report is insufficient? | [Compare three review cases](https://github.com/brenopoubel0324/agent-engineering-playbook/blob/main/demo/evaluations.md) |
| Can a Python tool inventory files without changing them? | [Read the storage tests](https://github.com/brenopoubel0324/android-storage-organizer/blob/main/tests/test_preparar_android.py) |
| What happens when Android can’t open a Google search? | [See the Kotlin tests for preserving the original URL](https://github.com/brenopoubel0324/finder-to-google/blob/main/app/src/test/java/br/com/findertogoogle/routing/LinkRouterIntegrationTest.kt) |
| Which watch features worked on real hardware? | [Check the Watch8 compatibility notes](https://github.com/brenopoubel0324/watchreserve-app/blob/main/COMPATIBILITY.md) |

### Three decisions from real projects

- [Recovering a timed-out request](https://github.com/brenopoubel0324/agent-engineering-playbook/blob/main/engineering-cases.md#agent-handoffs) · How I coordinate Codex and OpenCode, review results and compare model costs.
- [Investigating Android battery drain](https://github.com/brenopoubel0324/agent-engineering-playbook/blob/main/engineering-cases.md#android-battery-diagnostics) · Why a shorter wake lock alone can’t establish energy savings.
- [Scheduling builds on a busy laptop](https://github.com/brenopoubel0324/agent-engineering-playbook/blob/main/engineering-cases.md#build-scheduling) · When I reuse CI results and when I need a physical device.

[Try the interactive Decision lab](https://brenopoubel0324.github.io/agent-engineering-playbook/) · [Run the Python examples offline](https://github.com/brenopoubel0324/agent-engineering-playbook/tree/main/demo#decision-simulations) · [Explore the agent workflow](https://github.com/brenopoubel0324/agent-engineering-playbook/blob/main/orchestration.md#decision-flow)

## Featured projects

**[Agent Engineering Playbook](https://github.com/brenopoubel0324/agent-engineering-playbook)** shows how I review changes made with AI agents. In the [runnable Python example](https://github.com/brenopoubel0324/agent-engineering-playbook/tree/main/demo), two checks passed, but one ran against an older build. The reviewer has to decide what to test again.

**[Media Actions for Routines](https://github.com/brenopoubel0324/media-actions-for-routines-app)** adds playback controls to Samsung Routines, along with Android widgets and Wear OS shortcuts. [Stable phone release](https://github.com/brenopoubel0324/media-actions-for-routines-app/releases/tag/v0.36).

**[WatchReserve](https://github.com/brenopoubel0324/watchreserve-app)** puts battery-saving shortcuts within reach on a Galaxy Watch. The project documents what I tested on the Watch8 and where support depends on firmware. [Technical preview](https://github.com/brenopoubel0324/watchreserve-app/releases/tag/v0.2.2).

**[Android ADB QoL](https://github.com/brenopoubel0324/android-adb-qol)** shows how I guide AI agents through everyday Android tasks over ADB. The [home screen guide](https://github.com/brenopoubel0324/android-adb-qol/blob/main/app-drawer/README.md) walks through organizing apps, checking the result and undoing changes. The guides are in Portuguese.

**[Finder to Google](https://github.com/brenopoubel0324/finder-to-google)** opens supported Samsung Finder searches in the Google app and sends other links to the browser you choose. [Release candidate](https://github.com/brenopoubel0324/finder-to-google/releases/tag/v1.1.0-rc.5).

Other work includes a [PowerShell guide for planning disk space before Android builds](https://github.com/brenopoubel0324/windows-disk-space-playbook) and a [shared JVM and Android library for voluntary support links](https://github.com/brenopoubel0324/apoio-apps).

## Android systems and device engineering

I build and maintain two Android apps in private repositories, **AtlasControl** and **TalosBatteryControl**. Both deal with a problem I also encountered in backend integrations. When a request goes through but confirmation never arrives, what should the user do next?

### [Atlas Control](https://github.com/brenopoubel0324/atlas-control-app) · Managing apps in batches

Imagine freezing ten apps and losing access halfway through. Retrying all ten could repeat successful work. I designed the Freezer screen to show which apps need another check.

[![Atlas Freezer showing ready, pending, frozen and needs review states](github-assets/atlas-states.png)](https://github.com/brenopoubel0324/atlas-control-app#one-action-four-states)

*Android development preview with fictional apps. The last panel shows an alternative outcome.*

**How I test it.** I use simulated states to review what a user sees when access drops. A device test has a different job. It needs to confirm the target app changed state and can be restored.

[Explore search and dark mode](https://github.com/brenopoubel0324/atlas-control-app#finding-an-app) · [Try a similar retry decision in the browser](https://brenopoubel0324.github.io/agent-engineering-playbook/)

### [Talos Battery Control](https://github.com/brenopoubel0324/TalosBatteryControl-Releases) · Charging on Samsung Galaxy devices

A user taps **Pause**, but the battery is still receiving power. I designed Talos to show both facts together so the user can see what the phone is doing while the request is pending.

<p>
  <a href="https://github.com/brenopoubel0324/TalosBatteryControl-Releases#charging-and-pause-requests"><img src="github-assets/talos-charging.png" width="32%" alt="Talos in English showing charging allowed"></a>
  <a href="https://github.com/brenopoubel0324/TalosBatteryControl-Releases#charging-and-pause-requests"><img src="github-assets/talos-pause.png" width="32%" alt="Talos in Portuguese showing a pending pause and positive battery power"></a>
</p>

*Two independent Android previews with simulated readings. The dark screen shows the pending request.*

**What depends on hardware.** A phone may report temperature and power even when its firmware or permissions limit charging controls. I check wired and wireless behavior separately.

[Explore thermal settings on a tablet](https://github.com/brenopoubel0324/TalosBatteryControl-Releases#finding-a-thermal-setting-on-a-tablet) · [Check compatibility and test builds](https://github.com/brenopoubel0324/TalosBatteryControl-Releases#compatibility)

### Making test evidence easier to keep

Android UI tests can produce identical images in Debug and Release. I built a Python tool that stores matching files once and records every original path and SHA-256 digest. In a local replay of two Talos CI runs, I restored **4,055 files** and verified their contents. The combined ZIP size fell from **142.8 to 79.4 MiB**. That measures archive size on this sample. Actual storage usage also depends on how long each copy is kept.

## App previews

**Media Actions for Routines** · Android widget design preview

![Playback widget design at three heights](github-assets/media-actions.png)

**WatchReserve** · Wear OS emulator screenshot

<img src="github-assets/watchreserve.png" width="220" alt="WatchReserve battery-saving screen in a Wear OS emulator">

This screenshot shows the shortcut in an emulator. See the [WatchReserve compatibility notes](https://github.com/brenopoubel0324/watchreserve-app/blob/main/COMPATIBILITY.md) for the tests on actual Watch8 hardware.
