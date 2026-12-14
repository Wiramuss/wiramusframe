<p align="center">
  <img src="resources/icon.png" alt="WiramusFrame logo" width="120">
</p>

<h1 align="center">WiramusFrame</h1>

<p align="center">
  <b>An open-source, Overwolf-free Warframe companion:</b><br>
  relic reward overlay (works with Turkish and English game clients), inventory, mastery plan and market.
</p>

<p align="center">
  <a href="https://github.com/Wiramuss/wiramusframe/releases/latest"><img alt="Release" src="https://img.shields.io/github/v/release/Wiramuss/wiramusframe"></a>
  <a href="https://github.com/Wiramuss/wiramusframe/releases"><img alt="Downloads" src="https://img.shields.io/github/downloads/Wiramuss/wiramusframe/total"></a>
  <a href="LICENSE"><img alt="License: GPL-3.0" src="https://img.shields.io/github/license/Wiramuss/wiramusframe"></a>
  <a href="https://github.com/Wiramuss/wiramusframe/actions/workflows/ci.yml"><img alt="CI" src="https://github.com/Wiramuss/wiramusframe/actions/workflows/ci.yml/badge.svg"></a>
  <a href="#security-and-virus-scanning"><img alt="VirusTotal" src="https://img.shields.io/badge/VirusTotal-every%20release%20scanned-394EFF?logo=virustotal&logoColor=white"></a>
  <a href="https://github.com/sponsors/Wiramuss"><img alt="Sponsor" src="https://img.shields.io/badge/sponsor-GitHub%20Sponsors-ea4aaa"></a>
</p>

<p align="center"><a href="README.md">Türkçe</a> · <a href="https://github.com/Wiramuss/wiramusframe/releases/latest"><b>Download</b></a> · <a href="CHANGELOG.md">Changelog</a></p>

<p align="center"><img src="docs/screenshots/overlay-oyun-ici.png" alt="WiramusFrame cards on the relic reward screen: platinum, ducats, best pick and set status" width="820"></p>
<p align="center"><em>The relic reward screen in a Turkish game client: platinum, ducats, a star on the best pick and set status above every part.</em></p>

When you open a relic, WiramusFrame shows each reward's **platinum and ducat value**, **how many parts of the set you own** and the
"what if I take it" outcome **on top of the game**. It is a standalone Windows app; Overwolf is not required.

> Independent fan project. Not affiliated with Digital Extremes or warframe.market. Warframe is a trademark of Digital Extremes Ltd.
> By using the software you accept the [Terms of Use](TERMS.md) (in Turkish and English).

## Features

| | |
| --- | --- |
| **Relic reward overlay**: platinum, ducats, best pick, set status, vaulted flag. Manual scan: Ctrl+Shift+R. | <img src="docs/screenshots/tarama-gecmisi.png" alt="Overlay and scans screen" width="420"> |
| **Overview**: mastery rank, platinum/ducats/credits/endo, sellable inventory value. | <img src="docs/screenshots/genel-bakis.png" alt="Overview screen" width="420"> |
| **Inventory**: prime parts, sets, missing parts, totals, "surplus only" filter, one-click warframe.market listing. | <img src="docs/screenshots/envanter.png" alt="Inventory screen" width="420"> |
| **Relic planner**: which relics are worth opening by expected platinum/ducats. | <img src="docs/screenshots/relic-planlayici.png" alt="Relic planner" width="420"> |
| **Fast mastery plan**: groups items by mission to reach the next mastery rank. | <img src="docs/screenshots/ustalik.png" alt="Mastery helper" width="420"> |
| **Sets**, foundry, rivens, warframe.market listings. | <img src="docs/screenshots/setler.png" alt="Set manager" width="420"> |

Inventory without memory reading: scan the on-screen Inventory/Foundry page with **Ctrl+Shift+I**, import the "N Owned" counts from
the reward screen, and let `EE.log` decrement opened relics automatically.

## Download and install

1. Download `WiramusFrame-Setup-x.y.z.exe` from [Releases](https://github.com/Wiramuss/wiramusframe/releases/latest).
2. Optionally [verify it](#verify-the-installer).
3. Run it. The installer is **not code-signed yet**, so Windows SmartScreen may show "Unknown publisher":
   click **More info → Run anyway**.
4. Read and accept the Terms of Use on first launch.
5. Run Warframe in **Borderless fullscreen** or windowed mode so the overlay can be drawn.

## How it works

- Captures the reward screen, reads item names with **OCR** (Tesseract) and matches them against game data.
- Detects that a relic was opened from the game's own **EE.log**.
- Prices come from warframe.market; item data from Digital Extremes' public exports.
- No code injection, no game file changes, no in-game automation.
- Stack: Electron + React + TypeScript. Layout: `src/core` (OCR, game data, inventory, EE.log), `src/main` (Electron, overlay), `src/renderer` (UI).

## Security and virus scanning

**Every release installer is automatically scanned on [VirusTotal](https://www.virustotal.com/) by GitHub Actions, and the
scan link is added to the release notes.** A `SHA256SUMS.txt` is published with each release. Only trust files downloaded from this
repository's [Releases](https://github.com/Wiramuss/wiramusframe/releases) page. Releases are built from source by the public
`.github/workflows/release.yml` workflow.

> Honest note: older releases built locally (for example v0.2.0) may not have a scan link; you can upload the file to VirusTotal yourself.
> New unsigned apps occasionally get a false positive from a single antivirus engine. When in doubt, review the source and build it yourself.

### Verify the installer

```powershell
Get-FileHash .\WiramusFrame-Setup-0.2.0.exe -Algorithm SHA256
```

The output must match the value in the release's `SHA256SUMS.txt`.

### Optional automatic inventory (memory reading): transparency

It is **off by default** and needs explicit consent in Settings. When enabled, the app **read-only** (`PROCESS_VM_READ`) scans the running
`Warframe.x64.exe` process for **your own session credentials** (`accountId` and `nonce`) and sends them only to Digital Extremes'
inventory endpoint to fetch your own inventory. It never writes to or injects into the game (see `src/core/memory.ts`).

- Like any tool that reads another process's memory, this can trigger **heuristic antivirus detections**.
- It may **violate Warframe's terms of use** and could get your account suspended. You are solely responsible ([TERMS.md](TERMS.md)).
- To avoid the risk, leave it off and fill your inventory via screen scanning (Ctrl+Shift+I) or JSON import.

Report vulnerabilities privately: [SECURITY.md](SECURITY.md).

## Privacy

No ads, analytics or telemetry; nothing is sent to the developers. Network targets in the code: warframe.market, Digital Extremes'
public data/images, warframestat.us price data, and, only if the optional automatic inventory is enabled, the DE inventory endpoint.
Settings, inventory and scan history stay in `%APPDATA%\WiramusFrame` on your machine. See [PRIVACY.md](PRIVACY.md).

## FAQ

**Will I get banned?** In the default mode the app only reads screenshots and `EE.log` and does not touch the game. Still, Digital Extremes leaves
third-party software use at the user's risk and no guarantee can be given. Memory-reading automatic inventory is riskier and off by default.

**The overlay does not show.** Use Borderless fullscreen or windowed mode; trigger a manual scan with Ctrl+Shift+R.

**A reward was misread.** Use the [OCR report form](https://github.com/Wiramuss/wiramusframe/issues/new?template=ocr-yanlis-odul.yml) with a screenshot (blur other players' names).

**Which languages?** UI in Turkish/English; reward OCR works with Turkish and English game clients. New language contributions are very welcome.

**macOS / Linux?** Windows only for now.

## Build from source

Requirements: Windows, Node.js 22 (`.nvmrc`), Python 3 (`pip install pillow`).

```bash
npm ci
python scripts/gen_fixtures.py 60 99  # synthetic reward screens for OCR tests
npm run typecheck && npm test
npm start                             # build + run
npm run dist                          # installer into release/
```

## Contributing

Bug reports and feature requests: [Issues](https://github.com/Wiramuss/wiramusframe/issues/new/choose). Code: [CONTRIBUTING.md](CONTRIBUTING.md).
Most wanted: new game languages, Linux support. Donations via [GitHub Sponsors](https://github.com/sponsors/Wiramuss) are voluntary and
carry no extra features or support guarantees.

## License and disclaimer

[GPL-3.0](LICENSE). WiramusFrame is an independent fan project and is not affiliated with, endorsed or sponsored by Digital Extremes or
warframe.market. Warframe is a trademark of Digital Extremes Ltd. The software is provided "as is"; the authors accept no liability for
account suspension, data loss or any other damage.
