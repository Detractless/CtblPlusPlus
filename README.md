# CTBL++ (archived)

## Archived: no longer maintained

CTBL++ was an experimental project I started in June 2026 while I was learning to code. It was always a guest in someone else's system: a patched Cold Turkey UI plus background services, dependent on the host app not changing, with less control and more edge cases than building the app myself.

I'm now mainly on macOS, I don't have a Windows machine for this, and I'm not going to buy one just to keep it alive. My time is going to [Leko](https://github.com/Detractless/leko-enforcer). It is macOS-first and voice-first, with much less UI and less tinkering, so more of these ideas can actually fit.

The code and the recovery builds stay public for anyone who still needs them. Nothing here is supported or maintained, and please don't open new issues.

> [!IMPORTANT]
> CTBL++ **requires the paid version of Cold Turkey Blocker.** It is not a crack, bypass, or a way to get paid features for free; it runs *alongside* Cold Turkey and extends it. CTBL++ is an independent community project and is **not affiliated with or endorsed by** the Cold Turkey developer.

> [!WARNING]
> CTBL++ was beta software for hardcore enforcement. It is designed to be harder to bypass than standard Cold Turkey, so recovery and uninstall tradeoffs are serious. Known reports about uninstall / recovery issues include [issue #10](https://github.com/Detractless/CtblPlusPlus/issues/10) and [issue #11](https://github.com/Detractless/CtblPlusPlus/issues/11). These will not be fixed; the project is archived. Please review the known issues before installing.

---

Cold Turkey is one of the best blocking tools out there, but there are features the developer has said they don't plan to build. CTBL++ fills that gap. It runs alongside Cold Turkey and extends it with new lock types, enforcement mechanics, and features the community wants.

---

## MVP Features

<table>
<tr>
  <td width="190"><b>Queued Delay lock (shipped)</b><br><sub><code>available now</code></sub></td>
  <td>Cold Turkey normally requires a block to be <i>off</i> before you can change it, its most vulnerable moment and the easiest point to relapse. The Queued Delay lock type removes that moment entirely: instead of unlocking to make a change, you <b>queue</b> the change and it executes after a delay you chose <i>in advance</i>. There's nothing to re-lock and no instant access for an impulse to act on.</td>
</tr>
<tr>
  <td><b>Tamper resistance (shipped)</b><br><sub><code>available now</code></sub></td>
  <td>A background Engine service backed by two cross-monitoring watchdogs (Wd1 / Wd2). They watch the Engine and each other, restart on death, and mark themselves critical, making the enforcement layer hard to simply kill.</td>
</tr>
<tr>
  <td><b>Local AI categorization (planned)</b><br><sub><code>not shipped yet</code></sub></td>
  <td>A local AI feature that automatically categorizes sites, searches, and apps against your stated goals and adds them to the right blocklist without you having to manage it manually. Considering using TurboQuant, Gemma 4 E2B, Lfm2.5 1.2B or Gemma 3 1B, also -> scratch-blocks</td>
</tr>
</table>

For the full list of planned and shipped improvements, see [`FEATURES.md`](FEATURES.md).

---

## Getting started

> **Status:** CTBL++ is archived and unsupported. The prebuilt single-file installer is still on the [Releases](https://github.com/Detractless/CtblPlusPlus/releases) page, or you can build from source as described below.

### Prerequisites

- **Windows** (the solution targets `net10.0-windows`)
- **Cold Turkey Blocker (paid version)**, installed at its default location (`C:\Program Files\Cold Turkey`)
- [**.NET 10 SDK**](https://dotnet.microsoft.com/download)
- [**Node.js**](https://nodejs.org/) (used to build the patched web UI via webpack)
- An **Administrator** terminal (CTBL++ installs Windows services and patches files under `Program Files`)

### Build

The repo ships an interactive build menu; there is no `.sln`, so each project is built individually.

```bat
:: from the repo root, in an Administrator terminal
ctbl.bat
```

```
 ================================================
  CTBL++
 ================================================
  [1] Build all projects      <- builds Engine + Wd1 + Wd2, repackages Payload.zip, builds the Installer
  [2] Launch Installer
  [3] Launch Engine (console mode)
  [4] Publish single-file installer (Release, self-contained)
  [5] Clean project for GitHub (remove bin/obj)
  [0] Exit
```

Pick **[1] Build all projects**, then **[2] Launch Installer** to run the setup wizard.

### Patch the Cold Turkey UI

The CTBL++ interface is delivered by patching Cold Turkey's own web front-end (there is no separate window). To build and deploy the UI patch:

```powershell
# self-elevates to Administrator; backs up the original web folder first
.\Deploy.ps1
```

This runs the webpack build and replaces `C:\Program Files\Cold Turkey\web` with the patched UI, keeping a timestamped backup (`web.bak_<date>`) so you can roll back. Restart Cold Turkey for changes to take effect.

---

## Architecture

CTBL++ is a **multi-project .NET 10 (Windows)** solution. The UI is delivered by patching Cold Turkey's own web interface, and all real work happens in a background service that the UI talks to over a local REST API.

| Project | Type | Role |
|---|---|---|
| **CtblPlusPlus.Core** | Class library (headless) | Shared core: queue, persistence, security, lockdown, system & app control. Referenced by every other project. |
| **CtblPlusPlus.Engine** | Windows Service | The only process that does real work. Hosts the repositories, queue dispatcher, enforcer/lockdown battery, and the local REST API on `http://127.0.0.1:58123`. |
| **CtblPlusPlus.Wd1 / Wd2** | Windows Services | Watchdogs. Monitor the Engine and each other, restart on death, mark self critical. |
| **CtblPlusPlus.Installer** | WPF + WebView2 | The setup wizard. Embeds the published payload and ships the Cold Turkey installer. |

```
CtblPlusPlus.Core            (lowest layer, references no other project)
   ▲           ▲        ▲           ▲
   │           │        │           │
 Engine       Wd1      Wd2      Installer     (each references Core only)
```

The patched UI talks to the Engine over HTTP against `http://127.0.0.1:58123/api/...`.

---

## Project status & roadmap

Historical status: the project ended here in November 2026. At the time it was moving **away from a standalone desktop UI toward patching Cold Turkey's interface directly.** Final state:

- [x] Queued Delay lock type
- [x] Engine + dual-watchdog enforcement
- [x] Move from standalone window → patched Cold Turkey web UI
- [ ] Fix known bugs and remove dead code
- [ ] Finish incomplete parts of the core feature set
- [ ] Simplify over-complex areas
- [ ] Local AI categorization of sites / searches / apps
- [x] Prebuilt installer releases

---

## Not accepting contributions

CTBL++ is archived: no new issues, discussions, or pull requests. Work on the successor continues at [leko-enforcer](https://github.com/Detractless/leko-enforcer).

---

## License

Released under the [MIT License](LICENSE). Free to use, modify, and distribute with attribution.

---

<p align="center">
  <sub>CTBL++ is an independent community project and is not affiliated with or endorsed by the Cold Turkey developer.</sub>
</p>
