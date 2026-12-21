# KuKu Remote (`kuku-remote`)

**KuKu Remote** is an open-source, end-to-end encrypted remote desktop for **Windows, macOS, Linux, Android, iOS/iPadOS and the browser**, written in **Rust**. It streams desktops at up to **144 Hz**, controls phones without root, and opens a **persistent remote terminal without SSH** — including an AI-agent friendly **MCP gateway**. A pure-CPU **KuKu Remote Lite** edition keeps legacy machines (Windows 7, macOS 11, glibc 2.28 Linux) in the fleet.

Every official installer in GitHub Releases is built from this repository on GitHub-hosted runners and carries a **GitHub Artifact Attestation** you can verify.

<p align="center">
  <img src="assets/readme/en/home.png" alt="KuKu Remote desktop home (Bento workbench)" width="900" />
</p>

> All screenshots and animations in this README are rendered from fictional demo data (no real accounts, devices or IP addresses).

---

## Contents

- [Editions at a glance](#editions-at-a-glance)
- [Demos](#demos)
- [Feature tour](#feature-tour)
- [KuKu Remote Lite](#kuku-remote-lite)
- [Connectivity & self-hosting](#connectivity--self-hosting)
- [Security model](#security-model)
- [Install](#install)
- [Updates](#updates)

---

## Editions at a glance

| Edition | Runs on | Control others | Be controlled | Choose it when… |
|---|---|:---:|:---:|---|
| **KuKu Remote** (full, Tauri 2 + React) | Windows 10/11, macOS 12.3+, Linux x64/ARM64 | ✅ | ✅ | You want everything: Bento workbench, screen wall, terminal, file transfer, toolbox, wireless second display |
| **KuKu Remote Lite** (pure-CPU `cpui`, no WebView) | Windows 7 SP1–11, macOS 11+, Linux glibc ≥ 2.28 (UOS 20, Kylin V10 SP1, Debian 10+, Ubuntu 20.04+) | ✅ | ✅ | Old or locked-down machines, no WebView2/WebKitGTK, minimal footprint |
| **Android** (`full` / `controller` / `agent`) | Android 10+ arm64 | ✅ | ✅ | Phone-to-PC control, or rootless phone hosting with 10-finger touch |
| **iOS / iPadOS** | iOS 14+ | ✅ | Screen share only | iPhone/iPad controller with Magic Keyboard, Split View & widgets |
| **Web Controller** | Any modern browser (web-remote.kukuvm.com) | ✅ | — | Zero install on a borrowed or managed computer |
| **`kuku-remote-agent` + `kuku` CLI** | Headless Linux x86_64/aarch64, macOS | via CLI | ✅ (terminal / files / MCP) | Servers without a desktop, scripts and AI agents |
| **HarmonyOS NEXT** *(preview)* | `src-ohos/` + `ohos/` | ✅ | Screen share | No release package yet |

---

## Demos

<table>
  <tr>
    <th align="center">Remote desktop stage</th>
    <th align="center">Zero-SSH terminal</th>
  </tr>
  <tr>
    <td align="center"><img src="assets/readme/en/demo-stage.gif" alt="Opening a remote desktop and switching stream quality" width="440" /></td>
    <td align="center"><img src="assets/readme/en/demo-terminal.gif" alt="Persistent remote terminal with tmux and an AI CLI" width="440" /></td>
  </tr>
  <tr>
    <th align="center" colspan="2">KuKu Remote Lite — connect, switch quality, fullscreen with auto-hiding toolbar</th>
  </tr>
  <tr>
    <td align="center" colspan="2"><img src="assets/readme/en/demo-lite.gif" alt="KuKu Remote Lite remote session demo" width="720" /></td>
  </tr>
</table>

---

## Feature tour

### Home & device management

<table>
  <tr>
    <td width="50%"><img src="assets/readme/en/home.png" alt="Bento home" /></td>
    <td width="50%"><img src="assets/readme/en/devices.png" alt="Device manager" /></td>
  </tr>
</table>

- **Six top-level views**: Home · Devices · Remote Connect · File Transfer · Screen Wall · Toolbox.
- **Bento Workbench** (or **Classic Compact**) home: device card with OS, resolution, refresh rate and route; live **display snapshots**; a 2×4 **Quick Tools** grid (Reboot, Shut Down, Lock Screen, Terminal, Record, Screenshot, Send / Receive File); live **CPU / RAM / disk / network** telemetry; and your **favorite devices**.
- **Device manager**: search by name, remark or IP; **remarks**, **favorites ★**, **custom groups**, "offline · 3 h ago" timestamps, and distinct markers for Windows, macOS, Linux, Android, iOS/iPadOS, HarmonyOS, KuKuVM and browser (Chrome / Safari / Firefox / Edge) devices. Remarks, favorites and preferences roam across your devices in real time.
- **Virtual Devices (KuKuVM)**: Android VMs from KuKuVM appear next to physical devices, can be booted remotely and get silent APK installs.

### Connect anywhere

<p align="center"><img src="assets/readme/en/remote-connect.png" alt="Remote Connect" width="900" /></p>

- Connect with a **9-digit device ID**, LAN IP or hostname plus a **5-minute dynamic security code** or a **custom password** — or simply sign in: devices on the same account trust each other without prompts.
- **LAN discovery**, **favorites**, **QR-code login** (trusted or temporary device that signs out when idle), OAuth sign-in and **Private Cloud (zero login)** with your own relay.
- Routes are raced automatically: **LAN direct → WAN P2P (KRP-UDP) → your self-hosted relay → official multi-lane relay**, with a color chip showing which one you are on. NAT type detection, port-stride prediction and birthday-paradox hole punching keep P2P working behind most routers, Clash/TUN fake-IP, Tailscale and EasyTier.
- Per-device or global **Force Relay**, a TCP/WSS-only mode for networks that throttle UDP, a **pinned P2P listen port** with optional UPnP / NAT-PMP / PCP mapping and DDNS, and a configurable **network proxy**.

### Remote desktop stage

<p align="center"><img src="assets/readme/en/stage.png" alt="Remote desktop stage with control center" width="900" /></p>

- **Up to 144 fps** with hardware encoding (Windows DXGI → WGC → GDI capture + Media Foundation H.264, macOS ScreenCaptureKit + VideoToolbox, Linux X11/Wayland) and HDR tone mapping.
- **Quality presets** (Smart Auto, Original, Ultra, HD, Smooth, Low-latency, Saver) per device or as a global default; **viewport scale** Fit / 1:1 / Stretch / Custom (50–200 %), plus remote **system display scaling**, resolution modes and a live **minimap** when the image overflows.
- **Multi-monitor**: display tabs, all-displays view, one window per display, up to 4 **virtual extended displays**, and **Wireless Second Display** that turns a tablet, phone or laptop into an extra monitor.
- **Chrome-style tabs**: drag a session out into its own window and drop it back to merge; keep the main window or hide it behind the stage.
- **Keyboard done right**: Mac ↔ Windows modifier mapping (Smart Hybrid / Strict / Swap), capture of system shortcuts (Win, Alt+Tab, Cmd+Tab, Cmd+Space…), F1–F12 passthrough, trackpad gesture passthrough, Ctrl+Alt+Del and lock shortcuts.
- **Remote audio**, **Smart Clipboard** (text, images and files, with copy/paste and drag-and-drop in both directions), **recording and screenshots**, and toolbar modes (Smart / Pinned / Pull-tab / Locked with a floating ball).

### Screen wall

<p align="center"><img src="assets/readme/en/screen-wall.png" alt="Screen wall" width="900" /></p>

Watch many machines at once in Auto / 2×2 / 3×3 / 4×4 grids with Fit or Fill, 1 s – 5 s refresh, auto-connect and dim / wake all. Headless servers appear as terminal tiles; double-click any tile to open a dedicated 60–144 Hz session.

### Zero-SSH terminal, MCP gateway & CLI

<p align="center"><img src="assets/readme/en/terminal.png" alt="Zero-SSH terminal" width="900" /></p>

- Persistent multi-tab **PTY sessions** (PowerShell, zsh, bash) with split panes that **survive disconnects** — no SSH port exposed, works through every route above, including headless Linux servers via the ~6 MB static `kuku-remote-agent`.
- Tuned for **Claude Code, Codex, Gemini CLI and tmux**: Shift+Enter, bracketed paste, 0 ms out-of-band Ctrl+C, 256 KiB flow control, a mobile symbol bar and a loopback **OAuth callback tunnel** for CLI logins on remote servers.
- **MCP gateway** (`127.0.0.1:17581` or `kuku mcp stdio`) with 41 `kuku_*` tools for view / background / operate modes, per-scope host switches, a human-in-the-loop **pause hotkey** and an audit log.
- **`kuku` CLI**: `kuku remote devices | connect | exec | cp | ls | snap | forward | tunnel …` for scripts and automation.

### File transfer & APK install

<p align="center"><img src="assets/readme/en/files.png" alt="Dual-pane file transfer" width="900" /></p>

Dual-pane, end-to-end encrypted file manager with chunked transfers and drag-and-drop between panes. `.apk` and split `.apks` bundles are inspected offline and pushed to Android phones or KuKuVM (silent install on KuKuVM).

### Toolbox & port mapping

<p align="center"><img src="assets/readme/en/toolbox.png" alt="Toolbox" width="900" /></p>

Terminal, Wireless Second Display, file transfer, screen wall, APK installer and the **AI MCP Gateway & Security Center** in one place. **Port Mapping** forwards TCP ports (`-L`) or a SOCKS5 proxy (`-D`) through the encrypted session, with cloud sync, JSON import/export and host-side policy.

### Security & privacy

<p align="center"><img src="assets/readme/en/settings-security.png" alt="Host security settings" width="900" /></p>

- Host verification: dynamic security code, custom password, **manual approval**, optional verification even for your own account, and **paired trusted controllers**.
- **Host Privacy Blackout** (Ctrl+Alt+Shift+B) blanks the physical screen and hides the cursor while you work; **enable it by default** and **auto-lock the host on disconnect**, remembered per device.
- **Host guard banner** with emergency stop, **anti-fraud warning** before hosting is enabled, **App Lock** (PIN / pattern / biometrics) on mobile, a **Boss Key** that instantly hides every window, guest power-control restrictions, and a local security audit log.

### Personalize

<table>
  <tr>
    <td width="50%"><img src="assets/readme/en/settings-appearance.png" alt="Appearance settings" /></td>
    <td width="50%"><img src="assets/readme/en/announcements.png" alt="Announcements dialog" /></td>
  </tr>
</table>

Light / Dark / System appearance, accent palettes with a custom color picker, five base colors, adjustable corner radius, solid or gradient buttons and Bento / Classic home layouts — all in **Settings → General**. Announcements open in place from the bell, and **About → Changelog** is fetched live.

### Mobile controller

<table>
  <tr>
    <td align="center" width="25%"><img src="assets/readme/en/mobile-devices.png" alt="Mobile device list" width="230" /></td>
    <td align="center" width="50%"><img src="assets/readme/en/mobile-stage.png" alt="Mobile remote stage" width="460" /></td>
    <td align="center" width="25%"><img src="assets/readme/en/mobile-profile.png" alt="Mobile profile" width="230" /></td>
  </tr>
</table>

- **Screen Touch** or **Mouse Pointer** modes, a 3-state **virtual mouse** with scroll joystick, one-finger panning when zoomed, a full **PC keyboard** and a Termux-style two-row shortcut bar.
- Auto / landscape / portrait orientation, **Picture-in-Picture** when you switch apps, and an **Apps** tab that launches Android / KuKuVM apps remotely and pins them as home-screen shortcuts (desktop `.lnk` / `.app` / `.desktop`, Android shortcuts, iOS widgets).
- **Android flavors**: `controller` (zero sensitive permissions, verified with `aapt2` in CI), `agent` (rootless hosting with a 10-finger accessibility gesture synthesizer, internal audio, APK installer, AMOLED black-overlay keep-awake) and `full` (both).

---

## KuKu Remote Lite

<p align="center"><img src="assets/readme/en/lite-remote.png" alt="KuKu Remote Lite device list" width="900" /></p>

**KuKu Remote Lite** is a native, pure-CPU edition built with the [`cpui`](https://github.com/DEEIX-AI/cpui) toolkit. It needs **no WebView2, WebKitGTK or GPU driver**, ships as a single small binary, and shares the same Rust engine (`kuku-remote-backend`), account, bookmarks and relays as the full client.

| Platform | Baseline |
|---|---|
| Windows | Windows 7 SP1 – Windows 11 x64 (also Server 2008 R2+), no WebView2 |
| macOS | macOS 11 Big Sur+, Apple Silicon and Intel |
| Linux | x64 / ARM64 with glibc ≥ 2.28 — UOS 20, Kylin V10 SP1, Debian 10+, Ubuntu 20.04+; no GTK / WebKitGTK |

<table>
  <tr>
    <th align="center">Remote session with toolbar</th>
    <th align="center">Edge-to-edge fullscreen (toolbar auto-hides)</th>
  </tr>
  <tr>
    <td><img src="assets/readme/en/lite-stage.png" alt="Lite remote session" /></td>
    <td><img src="assets/readme/en/lite-stage-fullscreen.png" alt="Lite fullscreen" /></td>
  </tr>
  <tr>
    <th align="center">Host — be controlled</th>
    <th align="center">Relays & private cloud</th>
  </tr>
  <tr>
    <td><img src="assets/readme/en/lite-host.png" alt="Lite host tab" /></td>
    <td><img src="assets/readme/en/lite-relay.png" alt="Lite relay tab" /></td>
  </tr>
  <tr>
    <th align="center">Service, updates & diagnostics</th>
    <th align="center">Dark theme</th>
  </tr>
  <tr>
    <td><img src="assets/readme/en/lite-service.png" alt="Lite service tab" /></td>
    <td><img src="assets/readme/en/lite-remote-dark.png" alt="Lite dark theme" /></td>
  </tr>
</table>

- **Remote**: account devices split into **Online** and **Offline** groups with one-click **Connect**, plus LAN, private-cloud and direct-address connections.
- **Viewer**: Fit / 1:1, monitor switching, 30 / 60 fps, quality presets chosen automatically by route (Original on LAN, Ultra on P2P, Balanced on relay) and switchable from the toolbar, clipboard sync, Ctrl+Alt+Del, and **edge-to-edge fullscreen** whose toolbar appears at the top edge and hides when you move away (or pin it).
- **Host**: start / pause hosting, device ID and dynamic code, approval prompts, trusted controllers and MCP switches — the host still serves the terminal, files and MCP to full clients.
- **Account / Relay / Service**: password or QR login, self-hosted relays with encrypted share codes, private cloud, network proxy, LAN-only / relay-only modes, background service, launch at login, smart updates and diagnostics. Closing the window quits cleanly; tray mode is optional.
- **Deliberately not in Lite**: Bento workbench, screen wall, GUI file-transfer and terminal workbench, hot UI updates and mobile builds — use the full client for those.

---

## Connectivity & self-hosting

<p align="center">
  <img src="assets/krp-architecture.svg" alt="KuKu Remote 3-tier transport and E2EE architecture" width="880" />
</p>

1. **Tier 0 — LAN / WAN P2P (`KRP-UDP`)**: Happy-Eyeballs racing, UPnP / PCP / NAT-PMP, XOR FEC with NACK/TLP tail recovery; typical LAN latency 3–15 ms.
2. **Tier 1 — Your own relay, free and unrestricted**: deploy `kuku-relay` on a VPS, router or NAS with one command (systemd / Docker / compose; the in-app wizard generates the commands). Up to 16 striped lanes plus KRP-UDP forwarding and built-in STUN for zero-login P2P.
3. **Tier 2 — Official cloud mesh**: sign in to connect across NATs with multi-lane relays.

Relays are shared with **encrypted share codes** (`kuku-relay://enc1/…`) and can optionally sync across your devices (end-to-end encrypted or metadata-only). If your own relay is unreachable, KuKu Remote **asks before** falling back to official relays.

---

## Security model

- **Mandatory end-to-end encryption** on every route: `X25519` key exchange, `HKDF-SHA256`, `ChaCha20-Poly1305`, with `Ed25519` host identity pinning. Relays only see ciphertext; a changed host key requires explicit re-trust.
- **Fail-closed hosting**: a host refuses to listen without an account binding or a strong credential; unencrypted sessions get no input, files, clipboard or terminal.
- **Transparent builds**: installers are built from this repository with signed provenance; pinned signing identities keep OS permissions across updates.

---

## Install

[View all releases](..releases)

| Platform | Download | Run |
|----------|----------|-----|
| **Windows x64** | [KuKu-Remote-windows-x64.7z](..releases) | Run installer → launch KuKu Remote |
| **Linux x64** | [KuKu-Remote-Linux-x64.run](..releases) | `chmod +x` → run installer |
| **macOS Apple Silicon** | [`KuKu-Remote-<ver>-arm64.dmg`](..releases) | Open DMG → drag to Applications |

- The full client needs Windows 10/11 or macOS 12.3+; Lite supports Windows 7 SP1+ and macOS 11+.
- The Windows full client includes pre-login service and UAC secure-desktop support.
- On macOS, the full client's pinned signature keeps Screen Recording & Accessibility grants.

Verify that a file was built from this repository:

```bash
gh attestation verify <downloaded-file> --repo kukuvm/kuku-remote
```

---

## Updates

Official desktop builds update on three tracks: **UI bundles** in under a second (with an anti-brick boot watchdog), silent **core patches**, and full installers — all signed with Ed25519 and gated by an IPC ABI check.

---

## Related KuKu open-source repositories

| Repository | Purpose |
|---|---|
| `kukuvm/kuku-relay` | Self-hosted and community relay node |
| `kukuvm/kuku-gfx` | Zero-allocation lossless screen tile codec, 4-phase dirty diff & SIMD/WASM microkernel |
| `kukuvm/kuku-proto` | `KRP v1` wire codecs and mesh DTOs |
| `kukuvm/kuku-core` | Multi-touch, keymap, macro and input domain models |
| `kukuvm/kuku-apk` | Pure-Rust APK / APKS / AXML / ARSC inspector |

> **Scope**: all KuKu Remote clients (full, Lite, web, mobile), `kuku-remote-agent`, the CLI, the protocol/APK libraries and `kuku-relay` are open source. The managed KuKu Cloud control plane and the macOS KuKuVM engine are closed source.

---

## License

Licensed exclusively under **`AGPL-3.0-only`** (commercial OEM licensing available).
