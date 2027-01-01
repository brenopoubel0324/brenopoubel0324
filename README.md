# ![Breno Poubel — Backend, applied AI and Android](github-assets/breno-poubel.png)

I build backend services, conversational AI agents and integrations for business operations.

I used Python and FastAPI to connect WhatsApp conversations to CRM systems and track message delivery. I also worked directly with customers during B2B SaaS implementation.

**[Try the Decision Lab](https://brenopoubel0324.github.io/agent-engineering-playbook/)** · [Python code](https://github.com/brenopoubel0324/agent-engineering-playbook/blob/main/demo/decisions.py) · [Tests](https://github.com/brenopoubel0324/agent-engineering-playbook/blob/main/demo/tests/test_decisions.py) · [LinkedIn](https://www.linkedin.com/in/breno-poubel-20520021b/)

## When an agent replies late

A request times out after five seconds. A second later, the original reply arrives. Would you send the request again?

[![The original reply arrives at six seconds and is recovered for review without a second send](github-assets/recovery.png)](https://brenopoubel0324.github.io/agent-engineering-playbook/)

In this independent simulation, the first attempt stays pending. A duplicate reply leaves one result. Conflicting replies require a decision. *All data is synthetic.*

## How I review AI-assisted work

A test passed, but it ran on an older build. What still needs checking? [Compare three reviews](https://github.com/brenopoubel0324/agent-engineering-playbook/blob/main/demo/evaluations.md) · [See how I split the work](https://github.com/brenopoubel0324/agent-engineering-playbook/blob/main/orchestration.md)

## Android products

I build Android apps that help people check whether a requested change took effect.

[![Talos Battery Control shows a pending pause while the battery still receives about 7.8 W](github-assets/talos-request.png)](https://github.com/brenopoubel0324/TalosBatteryControl-Releases#charging-and-pause-requests)

*Talos development preview with simulated readings.*

In [Talos Battery Control](https://github.com/brenopoubel0324/TalosBatteryControl-Releases), tapping **Pause** records a request. A separate reading shows whether the battery is still charging. Some Galaxy devices can report power even when charging controls are unavailable. [Check device compatibility](https://github.com/brenopoubel0324/TalosBatteryControl-Releases#compatibility).

**[Atlas Control](https://github.com/brenopoubel0324/atlas-control-app)** faces a similar problem. Imagine freezing ten apps and losing access halfway through. Retrying all ten could repeat successful work. I designed the Freezer screen to show which apps still need a check.

[![Atlas Freezer showing ready, pending, frozen and needs review states](github-assets/atlas-states.png)](https://github.com/brenopoubel0324/atlas-control-app#one-action-four-states)

*Development preview with fictional apps. The last panel shows an alternative outcome.*

## Code you can inspect

**[Finder to Google](https://github.com/brenopoubel0324/finder-to-google)** preserves the original URL when the Google app is unavailable. [See the Kotlin routing tests](https://github.com/brenopoubel0324/finder-to-google/blob/main/app/src/test/java/br/com/findertogoogle/routing/LinkRouterIntegrationTest.kt).

**[Android Storage Organizer](https://github.com/brenopoubel0324/android-storage-organizer)** uses Python to inventory files before preparing changes. [Read the inventory tests](https://github.com/brenopoubel0324/android-storage-organizer/blob/main/tests/test_preparar_android.py).

## Apps for phones and watches

**[Media Actions for Routines](https://github.com/brenopoubel0324/media-actions-for-routines-app)** adds playback controls to Samsung Routines, Android widgets and Wear OS shortcuts. [Stable phone release](https://github.com/brenopoubel0324/media-actions-for-routines-app/releases/tag/v0.36).

[![Media Actions widget design preview at three heights](github-assets/media-actions.png)](https://github.com/brenopoubel0324/media-actions-for-routines-app)

**[WatchReserve](https://github.com/brenopoubel0324/watchreserve-app)** puts battery-saving shortcuts within reach on a Galaxy Watch. [Watch8 test notes](https://github.com/brenopoubel0324/watchreserve-app/blob/main/COMPATIBILITY.md) · [Technical preview](https://github.com/brenopoubel0324/watchreserve-app/releases/tag/v0.2.2)

<img src="github-assets/watchreserve.png" width="220" alt="WatchReserve battery-saving screen in a Wear OS emulator">

*Wear OS emulator screenshot. The Watch8 test notes cover physical hardware.*

## Keeping test evidence

I built a Python tool to store identical test images once and record each original path and SHA-256 digest. In a local replay of two Talos CI runs, I restored **4,055 files** and verified their hashes. Combined ZIP size fell from **142.8 to 79.4 MiB** in this sample.

## More work

[Android ADB guides in Portuguese](https://github.com/brenopoubel0324/android-adb-qol) · [How I review AI-assisted changes](https://github.com/brenopoubel0324/agent-engineering-playbook/blob/main/orchestration.md) · [Engineering field notes](https://github.com/brenopoubel0324/agent-engineering-playbook/blob/main/field-notes.md) · [LinkedIn](https://www.linkedin.com/in/breno-poubel-20520021b/)
