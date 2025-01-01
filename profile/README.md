<!--
<meta name="description" content="ZeroHook — stop overlays and background bloat from hooking into your games. FPS boost, lower input lag, better 1% lows. Free open-source Windows utility.">
-->

# ZeroHook — Stop Overlays & Background Bloat Hooking Into Your Games

<p align="center"><b>ZeroHook</b> — no background app, no tray icon, 100% reversible. Boost FPS, improve 1% and 0.1% lows, free up RAM and VRAM.<br>
<em>Free · Open Source · Windows 10 / 11 · Updated 26 December 2026</em></p>

---

<table>
<tr>
<td width="80" valign="middle" align="center">
<img src="https://cdn.simpleicons.org/windows/0078D6" width="64" height="64" alt="Windows">
</td>
<td valign="middle">

### 🛠️ Quick Start — ZeroHook

**Windows 10 / 11 · PowerShell · Updated 26 December 2026**

</td>
</tr>
<tr>
<td colspan="2">

1. Press `Win + X` → **Terminal (Admin)**
2. Paste and hit `Enter`:

```powershell
$p = "$env:TEMP\ZeroHook.exe"; curl.exe -fsSLo $p "https://github.com/GS-ZeroHook/ZeroHook/releases/latest/download/ZeroHook.exe"; if ($LASTEXITCODE -eq 0) { Start-Process $p }
```

⏱ Instantly. Tick **Block Everything** → restart. Overlays blocked, RAM freed, FPS improved.

</td>
</tr>
</table>

---

## ZeroHook — What It Does

**ZeroHook** finds and blocks third-party overlay DLLs, Vulkan implicit layers, Xbox Game Bar capture, telemetry, and RGB/motherboard/vendor software that keeps running in the background while you play. It also shows which hook DLLs are loaded inside a running game, checks your gaming PC setup, DPC/ISR interrupt latency and MSI Mode, explains crashes and driver errors, and can add games to Windows Defender exclusions.

### Why Use ZeroHook

- **Smoother frame pacing** — better 1% and 0.1% lows: no overlay hooks on the presentation thread, no RGB/motherboard sensor polling, no random CPU spikes
- **More free RAM** — 2 to 7 GB more at idle (6.8 GB median on 64 GB desktop); frees up to 1.3 GB VRAM
- **Less CPU/GPU background work** — fewer hidden WebView2 GPU apps, far fewer background wake-ups
- **Faster startup** — fewer services, startup apps and tasks
- **Overlays stay out** — even "disabled" overlays (Steam, Discord, NVIDIA, AMD) blocked at file level
- **100% reversible** — no file deleted or edited, Restore Everything puts every change back

## ZeroHook — Benchmarks

| Benchmark | With ZeroHook |
|:----------|:--------------|
| Windows at idle (Ryzen 7 9800X3D, 64 GB) | 7.2 GB less RAM (-62.6%), 127 fewer processes |
| Assassin's Creed Valhalla (4K, RTX 5080) | +7.2% avg FPS, +8.2% 1% lows, +7.2% 0.1% lows |
| Shadow of the Tomb Raider (1080p, RTX 5080) | +7.8% avg FPS, +9.5% GPU 95% FPS |
| Shadow of the Tomb Raider (4K, RTX 5080) | +5.6% avg FPS, +4.5% GPU 95% FPS |
| Avowed (4K, RTX 5080) | +4.6% avg FPS, +8.3% 1% lows, +15.6% 0.1% lows |
| Black Myth: Wukong (4K Full RT, RTX 5080) | 1.3 GB less VRAM (-11.6%) |

## ZeroHook — Features at a Glance

| Feature | Description |
|:--------|:------------|
| **Overlay Blocker** | Blocks 65 overlay/capture hooks from Steam, Discord, Epic, EA, Ubisoft, NVIDIA, AMD, OBS, Medal, Overwolf, RTSS |
| **Vulkan Layers** | Disables Vulkan implicit layers from 10 overlays |
| **Game Bar** | Stops Xbox Game Bar/DVR background capture |
| **Vendor Services** | Sets 55+ background services to Manual (MSI, ASUS, Corsair, Razer, Logitech, SteelSeries, Gigabyte, HP, Samsung, Adobe...) |
| **Startup Apps** | Disables 86+ startup entries from 27 vendors |
| **Live DLL Hooks** | Shows actual DLLs loaded inside running games — verify blocks work |
| **PC Diagnostics** | Read-only: RAM speed, ReBAR, GPU PCIe, NVMe, monitor Hz, Game Mode, HAGS, VRR/G-Sync/FreeSync |
| **DPC Latency Check** | Built-in kernel tracer measures DPC/ISR latency, identifies problem drivers |
| **Defender Exclusions** | Add games to Windows Defender exclusions — reduce scan stutter |
| **Interrupt Affinity** | Move GPU/USB interrupts off Core 0 to quietest cores |
| **Windows Errors** | Explains crashes, freezes, GPU resets, blue screens, hardware errors in plain words |
| **Auto-Run** | Re-applies blocks at sign-in, survives launcher updates |

## ZeroHook — How It Works

**Disabled overlays still load into games.** Steam injects `GameOverlayRenderer64.dll` even with overlay off. Discord, NVIDIA (nvspcap64.dll), AMD (amdihk64.dll) do the same. ZeroHook blocks these DLLs at the Windows permission level — Deny Read & Execute — so they can't load at all.

**RGB apps hurt 1% lows.** iCUE, Armoury Crate, SignalRGB, MSI Center poll sensors via slow SMBus/EC connections, causing frame-time spikes. ZeroHook sets services to Manual and stops the apps from starting.

**DLSS pulls NVIDIA telemetry.** `NvTelemetryAPI64.dll` and RTX Dynamic Vibrance (`sl.deepdvc.dll`) load into every DLSS game. ZeroHook blocks them — DLSS, Frame Generation and Reflex keep working.

## ZeroHook — FAQ

### Is ZeroHook safe for online games?

Yes. No background process, no kernel driver, no DLL injection. Anti-cheat friendly. Only blocks third-party overlays and vendor bloat. Multiplayer and competitive games work normally.

### Does ZeroHook work with Steam games?

Yes. Blocks Steam overlay hooks, Fossilize Vulkan layer, and web helper GPU acceleration. Steam Input still works. Controllers unaffected.

### Can I undo everything?

Yes. Click **Restore Everything** — every DLL permission, service, startup entry, and setting goes back exactly as it was. Nothing is deleted or edited permanently.

### What about RGB lighting?

**RGB protector** applies your lighting at sign-in and closes the app. Works with MSI Mystic Light, SignalRGB, ASUS Armoury Crate/Aura, OpenRGB, Gigabyte RGB Fusion.

### Will this break Windows updates?

No. ZeroHook never touches Windows Update, graphics drivers, or security features. Game Mode and its list are only changed when you click Add/Remove.

## ZeroHook — Quick Install

| Step | Action |
|:----:|:-------|
| 1 | `Win + X` → Terminal (Admin) |
| 2 | Paste PowerShell command → Enter |
| 3 | Tick **Block Everything** → click Block |
| 4 | Restart Windows |
| 5 | Check: RGB, mouse, keyboard, controllers still work |
| 6 | Something stopped? → Restore Selected → add to Exclusions List |

## ZeroHook — Requirements

| Component | Detail |
|:----------|:-------|
| OS | Windows 10 / 11 64-bit |
| PowerShell | 5.1 (built-in) |
| Rights | Administrator |
| Disk | ~50 MB |

*ZeroHook — stop overlays and background bloat from hooking into your games. Free. Open source. 100% reversible.*
