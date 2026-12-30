<div align="center">
  <img src="docs/images/icon.png" width="86" alt="">
  <h1>Speed Test · Graphite</h1>
  <p>See what your Windows laptop is downloading and uploading, even with the dashboard closed.</p>
  <p><strong>v2.6</strong> · Windows x64 · Go · English / Özbekça / Русский</p>
  <p><a href="https://github.com/komilovravshan/SpeedTest-Graphite/releases/download/v2.6/SpeedTest-Graphite-2.6-x64.exe"><strong>Download for Windows x64 · 7.6 MB</strong></a> · <a href="https://github.com/komilovravshan/SpeedTest-Graphite/releases/tag/v2.6">Release notes</a> · <a href="checksums/v2.6.txt">SHA-256</a></p>
  <p><a href="#quick-start">Quick start</a> · <a href="docs/UZ.md">Özbekça</a> · <a href="docs/RU.md">Русский</a> · <a href="CHANGELOG.md">Changelog</a> · <a href="USAGE.md">Usage</a></p>
</div>

![Graphite dashboard with live rates, Wi-Fi and Ethernet totals and per-app usage](docs/images/dashboard.png)

*Rendered from the app with sample data. The figures are illustrative.*

## Quick start

1. In **Releases**, choose **SpeedTest-Graphite-2.6-x64.exe**. Save the file in a permanent folder.
2. Run **SpeedTest-Graphite-2.6-x64.exe**. No separate Go installation is needed. Select **UZ**, **RU** or **EN** at the top.
3. Open **Indicator settings** to choose a screen position, units and size. Enable **Start with Windows** only if you want automatic startup.
4. **×** hides the dashboard. Click the tray icon to bring it back. Right-click the tray icon and choose **Exit** to stop monitoring.

The release build is unsigned. Compare the EXE's SHA-256 digest with the release checksum before opening it. A matching digest checks file integrity, not publisher identity.

## Which number should I read?

| Question | Where to look |
| --- | --- |
| How fast is a transfer right now? | The floating indicator shows current download ↓ and upload ↑. |
| How fast could this connection go? | **Speed test** requests an 8 MB download and a 2 MB upload from Cloudflare, plus a small warm-up. Results depend on the network path. |
| Why is the arrow green at zero speed? | Arrow color reflects reachability, latency, variation and loss. An idle connection can be healthy. |
| Which app used my data? | Pick a day, week or month in **Data usage**. Enable app tracking if Windows requests elevation. |
| Can I limit one program? | Select an eligible executable under **App usage**. The limit applies to upload in Mbps. |

**Timing.** Both power modes target 50 ms counter reads. The graph uses 100 ms buckets. The numbers update twice per second using the preceding 500 ms average. Windows scheduling and driver reporting can affect actual timing. **1 MB/s = 8 Mbps** in decimal units.

<details>
<summary><strong>Indicator settings and shortcuts</strong></summary>

![Indicator settings with five positions and a live preview](docs/images/indicator.png)

- The standard indicator is 210 × 30 px. The 2× preview only appears in settings.
- With click-through on, you can click buttons behind the indicator. Hide on hover enables click-through.
- Turn click-through off to drag the indicator. Use the tray menu to change it if the indicator disappears under the pointer.
- White arrows mean the check is off or waiting for a sample. Green, yellow and red indicate good, degraded and poor connectivity.
</details>

## Permissions and limits

Basic monitoring starts without requesting elevation. Windows may require administrator access for Event Tracing for Windows (ETW). Upload limits use Windows QoS and require elevation. App totals can differ from adapter totals because of local traffic, unsupported adapters, unavailable process names or missed events. This tool is unsuitable for billing.

**Version 2.6 verification.** Portable tests and a Windows x64 cross-build passed. Real Windows tray behavior, ETW attribution, QoS enforcement and resource use still need native verification. See the [test record](docs/TESTING.md).

[Privacy and removal](docs/PRIVACY.md) · [Troubleshooting](docs/HELP.md) · [Security](SECURITY.md) · [Contributing](CONTRIBUTING.md) · [Third-party notices](THIRD_PARTY_NOTICES.md)

## Verify the download

In PowerShell, open the folder containing the file and run

```powershell
Get-FileHash .\SpeedTest-Graphite-2.6-x64.exe -Algorithm SHA256
```

Compare the result with the [v2.6 SHA-256 value](checksums/v2.6.txt). If it differs, do not run the file.

This is the public documentation and feedback repository. The application source is private. GitHub's automatically generated source archives contain these documents. To run the app, select the **EXE** in the release assets.
