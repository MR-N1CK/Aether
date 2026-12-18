<p align="center">
  <img src="docs/assets/hero-banner.svg" alt="Aether — Read-only Linux threat hunting and compromise assessment engine" width="880">
</p>

<p align="center">
  <a href="#request-access"><strong>Request Access</strong></a>
  &nbsp;&middot;&nbsp;
  <a href="#flight-deck"><strong>Flight Deck</strong></a>
  &nbsp;&middot;&nbsp;
  <a href="#field-recipes"><strong>Field Recipes</strong></a>
  &nbsp;&middot;&nbsp;
  <a href="#capabilities"><strong>Capabilities</strong></a>
  &nbsp;&middot;&nbsp;
  <a href="#architecture"><strong>Architecture</strong></a>
  &nbsp;&middot;&nbsp;
  <a href="#comparison"><strong>Comparison</strong></a>
  &nbsp;&middot;&nbsp;
  <a href="#benchmarks"><strong>Benchmarks</strong></a>
  &nbsp;&middot;&nbsp;
  <a href="https://mr-n1ck.github.io/Aether/"><strong>Web Showcase</strong></a>
  &nbsp;&middot;&nbsp;
  <a href="#technical-reference"><strong>CLI Reference</strong></a>
</p>

<p align="center">
  <!-- Tier 1: Platform & Access -->
  <a href="#request-access"><img src="https://img.shields.io/badge/Access-Request_Build_or_Demo-38bdf8?style=flat-square&labelColor=0a0f1d" alt="Request Access"></a>
  <a href="https://go.dev/"><img src="https://img.shields.io/badge/Built_With-Pure_Go_1.26-0284c7?logo=go&logoColor=white&style=flat-square" alt="Built with Pure Go 1.26"></a>
  <a href="#request-access"><img src="https://img.shields.io/badge/Platform-Linux_amd64_%7C_arm64-0e7490?style=flat-square&labelColor=0a0f1d" alt="Linux amd64 and arm64"></a>
  <a href="SECURITY.md"><img src="https://img.shields.io/badge/Security-Responsible_Disclosure-0f172a?style=flat-square&labelColor=0a0f1d" alt="Security Policy"></a>
</p>
<p align="center">
  <!-- Tier 2: Security, Compliance & Coverage -->
  <a href="#forensic-safety-invariant"><img src="https://img.shields.io/badge/Forensics-O__NOATIME_Read--Only-064e3b?style=flat-square&labelColor=0a0f1d" alt="Forensic Invariant: O_NOATIME"></a>
  <a href="#forensic-safety-invariant"><img src="https://img.shields.io/badge/Telemetry-Zero_Outbound-064e3b?style=flat-square&labelColor=0a0f1d" alt="Zero Outbound Telemetry"></a>
  <a href="https://attack.mitre.org/"><img src="https://img.shields.io/badge/MITRE_ATT%26CK-Enriched-9f1239?style=flat-square&labelColor=0a0f1d" alt="MITRE ATT&amp;CK Mapped"></a>
  <a href="#multi-distribution-grounding"><img src="https://img.shields.io/badge/Distros-Debian_%7C_Alpine_%7C_Arch_%7C_RPM-0c4a6e?style=flat-square&labelColor=0a0f1d" alt="Multi-Distro Support"></a>
</p>
<p align="center">
  <a href="#benchmarks"><img src="docs/assets/accuracy-badge.svg" alt="Synthetic corpus validation; see measured results and limitations"></a>
</p>

<br>

<p align="center">
  <img src="docs/assets/bento-telemetry.svg" alt="Aether Architecture Specifications: 75.5k LOC Pure Go, Zero Execution, 4 Distros, 60 FPS Flight Deck" width="880">
</p>

<a id="forensic-safety-invariant"></a>
> [!IMPORTANT]
> **Forensic Safety Invariant & Chain of Custody**  
> Target inspection is 100% static and read-only. Persistent file reads use restrictive `safeopen` flags (`O_RDONLY | O_NOFOLLOW | O_CLOEXEC | O_NONBLOCK`) and attempt `O_NOATIME`; unprivileged fallback can allow access-time updates. Kernel pseudofilesystems (`/proc`, `/sys`) use bounded readers. **Untrusted sample code is never executed.** Always keep generated reports and baseline files separate from inspected evidence.

<p align="center">
  <img src="docs/assets/divider-aurora.svg" alt="" width="880">
</p>

<a id="why-aether"></a>
## What Is Aether?

**Aether** is a high-assurance, read-only Linux compromise assessment and incident-response engine (~75,500 lines of Go across 30 packages). Engineered to perform like a precision instrument — calm, quiet surfaces where only verified threats stand out — Aether inspects live hosts or cold-mounted disk images for reverse shells, ransomware lockers, webshells, hidden rootkits, stealth persistence, UID-0 backdoors, and trojaned binaries.

Scans require zero kernel drivers, zero runtime agents, and zero outbound network access (`setup`, `update`, `rules starter-pack`, and `intel` downloads are explicit operator commands).

> [!NOTE]
> **Source Availability:** Aether's source code is maintained privately. If you would like an evaluation binary, live demonstration, or collaboration access, please reach out via **[Request Access](https://github.com/MR-N1CK/Aether/issues/new?template=access-request.yml)**.

<table>
<tr>
<td width="50%" valign="top">

<b>&nbsp;🔒 Zero Forensic Contamination</b><br>
<sub><i>Evidence untouched, nothing executed</i></sub><br><br>
Static inspection via <code>safeopen</code> with <code>O_NOFOLLOW</code> and <code>O_NOATIME</code> attempts. No kernel hooks, no agents left behind, and zero sample execution.

</td>
<td width="50%" valign="top">

<b>&nbsp;🧠 Dual-Engine Threat Parity</b><br>
<sub><i>Two runtimes, one deterministic verdict</i></sub><br><br>
Embedded rules evaluate identically through the portable pure-Go fallback interpreter (<code>CGO_ENABLED=0</code>) or Rust-compiled <b>YARA-X C-API</b>, backed by parity tests.

</td>
</tr>
<tr>
<td width="50%" valign="top">

<b>&nbsp;🎯 Signal, Not Noise</b><br>
<sub><i>Multi-distro package grounding</i></sub><br><br>
Native parsers for <b>Debian/Ubuntu dpkg</b>, <b>Alpine APK</b>, <b>Arch Pacman</b>, and <b>RPM</b> validate system tool digests so legitimate admin utilities stay quiet.

</td>
<td width="50%" valign="top">

<b>&nbsp;📦 Air-Gapped Portability</b><br>
<sub><i>Single static binary, zero runtime</i></sub><br><br>
~10 MB stripped pure-Go builds for <code>linux/amd64</code> and <code>linux/arm64</code>. Drop onto an isolated host over SSH or USB and start hunting immediately.

</td>
</tr>
<tr>
<td width="50%" valign="top">

<b>&nbsp;🖥️ Aurora Command Deck 2.6</b><br>
<sub><i>Calm surfaces, high-contrast findings</i></sub><br><br>
60 FPS Bubbletea TUI with staggered reveal waves, eased verdict counters, ETA telemetry, and readline filters — paired with CSP-nonced HTML &amp; NDJSON.

</td>
<td width="50%" valign="top">

<b>&nbsp;🕳️ Rootkit-Aware Live &amp; Cold Triage</b><br>
<sub><i>Built for endpoints that lie</i></sub><br><br>
Two-pass hidden-PID sweeps (<code>Fstatat</code>), 3-way <code>kallsyms</code> DKOM reconciliation, <code>/memfd:</code> detection, Unix-socket IPC checks, and eBPF hook audits.

</td>
</tr>
</table>

<p align="center">
  <img src="docs/assets/divider-aurora.svg" alt="" width="880">
</p>

<a id="flight-deck"></a>
## Aurora Flight Deck & Motion Showcase

Every surface shares the **Aurora Noir** visual language: calm obsidian glass (`#050811` &rarr; `#0A0F1D`), semantic severity lighting reserved strictly for real indicators, and smooth `ease-out-quart` state transitions.

<p align="center">
  <img src="docs/assets/command-center.gif" alt="Aether Flight Deck: live threat hunt, card navigation, streaming findings, and interactive dossier" width="880">
</p>

<p align="center">
  <kbd>1</kbd>–<kbd>5</kbd> Tabs &nbsp;&middot;&nbsp;
  <kbd>j</kbd>/<kbd>k</kbd> Navigate &nbsp;&middot;&nbsp;
  <kbd>Enter</kbd> Dossier &nbsp;&middot;&nbsp;
  <kbd>/</kbd> Readline Filter &nbsp;&middot;&nbsp;
  <kbd>x</kbd> Expand Evidence &nbsp;&middot;&nbsp;
  <kbd>s</kbd> Sort &nbsp;&middot;&nbsp;
  <kbd>p</kbd>/<kbd>y</kbd>/<kbd>c</kbd> Yank (OSC 52) &nbsp;&middot;&nbsp;
  <kbd>?</kbd> Palette &nbsp;&middot;&nbsp;
  <kbd>q</kbd> Quit
</p>

<details>
<summary><strong>Preview: Aurora Sweep Motion Signature (Flight Deck Loop)</strong></summary>
<br>
<p align="center">
  <img src="docs/assets/hero-loop.gif" alt="Aether Aurora Noir sweep-line motion loop across the flight-deck glass panel" width="820">
</p>
<p align="center">
  <sub>Degrades gracefully to static telemetry under <code>--no-anim</code>, <code>NO_COLOR</code>, or non-TTY pipes.</sub>
</p>
</details>

<p align="center">
  <img src="docs/assets/divider-aurora.svg" alt="" width="880">
</p>

<a id="request-access"></a>
## 🔑 Request Access & Deployment

Aether's source code is private, and compiled static binaries (`linux/amd64` &amp; `linux/arm64`) are shared directly upon request for security teams, incident responders, and researchers.

| Action | Link |
| :--- | :--- |
| **Request Evaluation Binary / Private Repo Access** | 👉 **[Open an Access Request Form](https://github.com/MR-N1CK/Aether/issues/new?template=access-request.yml)** |
| **Interactive Web Showcase & Architecture Preview** | 👉 **[mr-n1ck.github.io/Aether/](https://mr-n1ck.github.io/Aether/)** |
| **Author Profile** | 👉 **[github.com/MR-N1CK](https://github.com/MR-N1CK)** |

Once you have the compiled binary on your host:

```bash
# 1. Verify root/POSIX capabilities, distro package DBs, and memory bounds
./aether doctor

# 2. Try the built-in synthetic simulation safely (zero host risk)
./aether demo

# 3. Launch the 60 FPS Flight Deck interactive terminal UI
sudo ./aether
```

<p align="center">
  <img src="docs/assets/divider-aurora.svg" alt="" width="880">
</p>

<a id="field-recipes"></a>
## 🧭 Incident Response Field Recipes

Practical runbooks for live triage, dead-disk forensics, baseline drift hunting, and SIEM pipelines:

### 1. Live Host Flight Deck Triage
Launch the 60 FPS interactive TUI to inspect running processes, persistence hooks, sockets, containers, and kernel modules:
```bash
sudo ./aether
```

### 2. Cold Disk Image & Snapshot Forensics (With Kernel Reconciliation)
Audit an unbooted rootfs mount — optionally pairing `--proc-root` and `--sys-root` from a live capture/VM snapshot for offline hidden-PID, `kallsyms` DKOM, and eBPF checks:
```bash
sudo ./aether scan --root /mnt/suspect_rootfs \
  --proc-root /mnt/suspect_proc --sys-root /mnt/suspect_sys --plain
```

### 3. Self-Contained Air-Gapped HTML Dossier
Generate a single portable HTML report with strict `crypto/rand` CSP nonces, interactive kill-chain/topology views, MITRE matrix, and zero external requests:
```bash
sudo ./aether scan --quick --plain --html-out /tmp/aether-dossier.html
```

### 4. Baseline Delta Hunting (Suppress Known Host Noise)
Snapshot a known host once, then isolate newly introduced threats — unchanged `WARNING`/`NOTICE` items settle to `INFO` while `ALERT` & IOC hits always remain loud:
```bash
sudo ./aether scan /etc --plain --baseline-out /var/lib/aether-baseline.json
sudo ./aether scan /etc --plain --baseline /var/lib/aether-baseline.json
```

### 5. Role-Aware Waiver Profiles & SIEM NDJSON Streaming
Apply built-in environment profiles (`developer`, `desktop`, or `server`) while streaming machine-readable NDJSON findings with host redaction support:
```bash
sudo ./aether scan --full --profile server --redact-hosts --plain \
  --json-out /var/log/aether-events.ndjson
```

<p align="center">
  <img src="docs/assets/divider-aurora.svg" alt="" width="880">
</p>

<a id="capabilities"></a>
## 🛡️ Core Capabilities

<table>
<tr>
<td width="50%" valign="top">

<b>&nbsp;🧬 Static ELF Behavioral Engine</b><br>
&bull;&nbsp;Syscall import combos (reverse shell, C2 listener, ptrace injection, <code>memfd</code> dropper)<br>
&bull;&nbsp;<code>W⊕X</code> <code>PT_LOAD</code> &amp; executable stack detection<br>
&bull;&nbsp;Section Shannon entropy (<code>&gt; 7.20</code>), UPX, <code>DT_RPATH</code> hijack &amp; corrupt <code>e_shoff</code><br>
&bull;&nbsp;Go <code>pclntab</code> capability markers, <code>.rodata</code> C2 extraction &amp; <code>security.capability</code> xattrs

</td>
<td width="50%" valign="top">

<b>&nbsp;⚡ Dual Threat Engine &amp; Deep Decoding</b><br>
&bull;&nbsp;<b>25</b> embedded YARA rules (YARA-X C-API + pure-Go fallback parity)<br>
&bull;&nbsp;<b>4,300+</b> community rule pack generator (<code>aether rules starter-pack</code>)<br>
&bull;&nbsp;<b>17</b> regex families with depth-5 BFS decoding (gzip/zlib/bzip2, base64, hex, rot13, UTF-16LE, XOR)<br>
&bull;&nbsp;Magic-detected archive member scanning (<code>zip</code>, <code>jar</code>, <code>war</code>, <code>tar</code>, <code>tgz</code>)

</td>
</tr>
<tr>
<td width="50%" valign="top">

<a id="multi-distribution-grounding"></a>
<b>&nbsp;📦 Multi-Distro Package Grounding</b><br>
&bull;&nbsp;<b>Debian / Ubuntu</b> (<code>dpkg</code> status, md5sums &amp; diversions)<br>
&bull;&nbsp;<b>Alpine Linux</b> (<code>apk</code> installed database)<br>
&bull;&nbsp;<b>Arch Linux</b> (<code>pacman</code> local tree)<br>
&bull;&nbsp;<b>RHEL / Fedora</b> (<code>rpm</code> sqlite/ndb/bdb via <code>go-rpmdb</code>)

</td>
<td width="50%" valign="top">

<b>&nbsp;🔍 7 Live &amp; Cold Forensic Modules</b><br>
&bull;&nbsp;<b>Process:</b> Two-pass <code>Fstatat</code> hidden-PID sweep, <code>/memfd:</code>, RWX injection, Unix-socket IPC<br>
&bull;&nbsp;<b>Persistence:</b> cron, systemd generators, PAM, <code>ld.so</code>, D-Bus, polkit, GRUB, hosts blackholing<br>
&bull;&nbsp;<b>Kernel &amp; Net:</b> 3-way <code>kallsyms</code> DKOM check, eBPF probes, 18 taint bits, socket inode&rarr;PID map<br>
&bull;&nbsp;<b>Users &amp; Container:</b> UID-0 backdoors, shadow hygiene, container runtime socket exposure

</td>
</tr>
<tr>
<td width="100%" valign="top" colspan="2">

<b>&nbsp;📊 Three Output Surfaces, One Canonical Model</b><br>
&bull;&nbsp;<b>Aurora Flight Deck TUI</b> (60 FPS HUD, sparkline, 5-tab dossier) &nbsp;&bull;&nbsp; <b>CSP-Nonced HTML Dossier</b> (DOM-safe, topology graph, CSV export) &nbsp;&bull;&nbsp; <b>Plain ANSI &amp; NDJSON</b> (OSC 8 links, SIEM streaming)

</td>
</tr>
</table>

<p align="center">
  <img src="docs/assets/divider-aurora.svg" alt="" width="880">
</p>

<a id="architecture"></a>
## 🏗️ Architecture

<p align="center">
  <img src="docs/assets/pipeline-aurora.svg" alt="Aether Single-Pass Static Inspection Pipeline: safeopen, 7 Triage Modules, Dual Threat Engine, Multi-Surface Dossiers" width="880">
</p>

<details>
<summary><strong>Expand Full Architectural Flow Diagram</strong></summary>
<br>

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'darkMode': true, 'background': '#050811', 'primaryColor': '#0a0f1d', 'primaryTextColor': '#f8fafc', 'primaryBorderColor': '#38bdf8', 'lineColor': '#22d3ee', 'secondaryColor': '#10182b', 'tertiaryColor': '#050811' }}}%%
flowchart TD
  subgraph Input ["1. Target Acquisition"]
    Target["Live Host or --root / --proc-root / --sys-root"] --> safeopen["safeopen: O_RDONLY · O_NOFOLLOW · O_NOATIME"]
  end

  subgraph Triage ["2. Forensic Triage Modules"]
    safeopen --> M1["Process: hidden PIDs, /memfd:, RWX, Unix IPC"]
    safeopen --> M2["Persistence: systemd, cron, PAM, ld.so, D-Bus, polkit, GRUB"]
    safeopen --> M3["Privilege & Container: UID 0 clones, shadow, Docker/Podman sockets"]
    safeopen --> M4["Network & Kernel: inode-to-PID map, 3-way kallsyms DKOM, eBPF, taint"]
  end

  subgraph Engine ["3. Inspection & Grounding"]
    Triage --> Heuristics["17 Heuristics + Depth-5 BFS Decode + Archive Members"]
    Triage --> YARAX["Dual YARA-X Engine: Rust C-API / Pure-Go Fallback"]
    Triage --> ELF["Static ELF: imports, W⊕X, entropy, UPX, pclntab, C2 endpoints"]
    Triage --> IOC["IOC & TLSH Engine: hashes, domains, CIDRs, fuzzy similarity"]
    PkgDB[("4-Distro pkgdb: dpkg · apk · pacman · rpm")] -.-> Engine
  end

  subgraph Presentation ["4. Executive Output Surfaces"]
    Engine --> Verdict["Consolidation & Cross-Domain Verdict Matrix"]
    Verdict --> TUI["Flight Deck 2.6: 60 FPS Bubbletea HUD"]
    Verdict --> HTML["Air-Gapped HTML Dossier: CSP nonced + Interactive Topology"]
    Verdict --> JSON["Streaming NDJSON & Plain ANSI (OSC 8)"]
  end
```

</details>

<p align="center">
  <img src="docs/assets/divider-aurora.svg" alt="" width="880">
</p>

<a id="comparison"></a>
## ⚖️ Honest Comparison

Every capability below reflects verified internal engineering status:

| Capability | **Aether** | **Lynis** | **rkhunter** | **Loki** | **Osquery** |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Execution Posture** | **100% Static Read-Only** | Runs shell checks | Runs checks | Static scan | SQL daemon |
| **Forensic Opens (`O_NOATIME`)** | **Yes (`safeopen`)** | Standard opens | Standard opens | Standard opens | Standard opens |
| **Static ELF Behavioral & $W \oplus X$** | **Yes (Syscalls + Entropy)** | No | No | Partial | No |
| **Rootkit: 3-Way `kallsyms` DKOM** | **Yes** | No | Basic | No | No |
| **Live Process (`/memfd:`, RWX, IPC)** | **Yes** | No | Basic | No | Tables |
| **Multi-Distro Grounding (`pkgdb`)** | **4 formats built-in** | Shell calls | Limited | No | SQLite tables |
| **Offline Self-Contained HTML Dossier** | **Yes (Strict CSP)** | Text log | Text log | CLI log | External SIEM |
| **Signature Breadth** | **25 built-in + 4,300+ pack** | Rule checks | Hash/rootkit DB | Thousands | YARA extension |
| **OS Scope** | **Linux only** | Multi-OS | Unix/Linux | Multi-OS | Multi-OS |

<p align="center">
  <img src="docs/assets/divider-aurora.svg" alt="" width="880">
</p>

<a id="benchmarks"></a>
## 📊 Validation & Architecture Bounds

> [!NOTE]
> Detection results reflect Aether's internal synthetic contract corpus — not independent third-party telemetry. A clean scan establishes zero escalated indicators within inspected bounds and never guarantees absence of an unknown compromise.

| Dimension | Measured Contract / Specification |
| :--- | :--- |
| **Contract Corpus Validation** | **122 cases** targeting &ge; 95% precision, &ge; 95% recall, and **0 FP** across benign fixtures |
| **Real-World Profile Harness** | **14 environment profiles** (stock-host FP hardening measured **28 &rarr; 2 warnings**, `-93%` noise) |
| **Memory Buffer Budget** | **256 MiB** bounded inspection-buffer cap + per-file timeout watchdog (`30s` default) |
| **Test & Safety Verification** | **30 Go packages** across core detection, race checks, and YARA-X vs Go fallback parity |
| **Binary Footprint** | **~9.2–9.9 MB** static pure-Go builds (`linux/arm64` &amp; `linux/amd64`) |

<p align="center">
  <img src="docs/assets/divider-aurora.svg" alt="" width="880">
</p>

<a id="technical-reference"></a>
## 🔧 Technical Reference

<details>
<summary><strong>CLI Command &amp; Subcommand Suite</strong></summary>

| Command | Purpose |
| :--- | :--- |
| `aether` | Launch the interactive 60 FPS Aurora Flight Deck TUI (TTY mode) |
| `aether scan [path]` | Inspect target path or mount with modular flags (`--root`, `--proc-root`, `--sys-root`, `--profile`, `--baseline`) |
| `aether quick` / `aether full` | Presets for rapid volatile triage vs exhaustive single-filesystem audit |
| `aether doctor` | Check capabilities, distro `pkgdb` health, rules visibility, and memory bounds |
| `aether demo` | Run an offline synthetic compromise simulation safely |
| `aether ack <path> --reason "..."` | Record a SHA-256 cryptographic acknowledgement for verified benign artifacts |
| `aether rules validate \| starter-pack` | Lint custom `.yar` directories or assemble curated YARA-Forge starter packs |
| `aether intel import \| list` | Import offline hash, domain, IP/CIDR, and TLSH threat intelligence feeds |
| `aether setup \| update \| version` | Operator-initiated environment setup, signature updates, and build metadata |

</details>

<details>
<summary><strong>Forensic Triage Modules &amp; Detection Mechanics</strong></summary>

- **Process Hunter**: Two-pass `os.ReadDir("/proc")` vs `unix.Fstatat` sweep (hidden PIDs), ELF-verified `/memfd:` fileless execution, anonymous RWX region detection, `comm`/`exe`/`cmdline` masquerading, deleted binaries, environment hijacks (`LD_PRELOAD`), and Unix-socket IPC triage.
- **Persistence Audit**: `systemd` units/timers/generators, cron &amp; `at` spools, `ssh` `authorized_keys`/`sshd_config`/`ProxyCommand`, shell profiles, `ld.so.preload`, `pam_exec`, `rc.local`/udev/sudoers/APT/binfmt, plus D-Bus, polkit, NetworkManager/DHCP, GRUB, initramfs, `/etc/hosts` blackholing, `nsswitch`, and firewall hooks.
- **Kernel &amp; Network**: `/proc/modules` vs `/sys/module` mismatch + 3-way `kallsyms` DKOM reconciliation, 18 kernel taint flags, `modprobe` hooks, eBPF tracefs/bpffs probe inspection, and `/proc/net/*` socket-inode-to-PID mapping.
- **Accounts &amp; Containers**: Extra UID-0 accounts, duplicate UIDs, shadow hygiene, sudo/wheel/docker/lxd posture, and container socket mount exposure.

</details>

<p align="center">
  <img src="docs/assets/divider-aurora.svg" alt="" width="880">
</p>

## Access & Security Policy

Created and maintained by **[MR-N1CK](https://github.com/MR-N1CK)**.  
Full source code is kept private — **[Request Evaluation Access](https://github.com/MR-N1CK/Aether/issues/new?template=access-request.yml)** or review the **[Security Policy](SECURITY.md)**.

<p align="center">
  <img src="https://img.shields.io/badge/Aurora_Noir-75.5k_Lines_Go-0a0f1d?style=flat-square&labelColor=0e7490" alt="75.5k Lines Go">
  &nbsp;
  <img src="https://img.shields.io/badge/Zero_Sample_Execution-O__NOATIME-0a0f1d?style=flat-square&labelColor=064e3b" alt="Zero Sample Execution">
  &nbsp;
  <img src="https://img.shields.io/badge/Air--Gapped-Static_Linux_IR-0a0f1d?style=flat-square&labelColor=0284c7" alt="Air-Gapped Static Linux IR">
</p>
<p align="center">
  <sub><b>AETHER</b> &nbsp;&middot;&nbsp; Threat &amp; Forensic Scanner &nbsp;&middot;&nbsp; <i>signal, not noise &mdash; evidence, untouched</i></sub>
</p>
