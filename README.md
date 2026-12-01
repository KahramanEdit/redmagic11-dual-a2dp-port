<div align="center">

# 🎮 RedMagic 11 Pro — Dual A2DP Port

**Xiaomi Mi17 `multi_a2dp` → RedMagic 11 Pro (NX809J) feature port (RE + findings)**

[![Android](https://img.shields.io/badge/Android-16-3DDC84?style=for-the-badge&logo=android&logoColor=white)](#)
[![SoC](https://img.shields.io/badge/SoC-Snapdragon%208%20Elite%20Gen%205-FF6C37?style=for-the-badge&logo=qualcomm&logoColor=white)](#)
[![Status](https://img.shields.io/badge/Status-ARCHIVED%20%2F%20Help%20Wanted-red?style=for-the-badge)](#what-we-need-help-with)
[![Stack](https://img.shields.io/badge/Stack-Magisk%20%2B%20LSPosed%20%2B%20Frida-blueviolet?style=for-the-badge)](#context)
[![Author](https://img.shields.io/badge/Author-Clenix%20%2F%20Kahraman-111827?style=for-the-badge)](https://github.com/KahramanEdit)

</div>

---

## 📌 Overview

**Dual A2DP Port** is a reverse-engineering research project aiming to enable **simultaneous playback of the same music on two Bluetooth A2DP devices** on the **RedMagic 11 Pro (NX809J)** — a feature natively present on the **Xiaomi 17 (Mi17, "nezha")**.

Both devices share the same SoC class (Snapdragon 8 Elite Gen 5), but the feature is not a simple "copy a few functions" task: Mi17 ships its own **MiuiBluetooth fork**, while RedMagic uses **stock AOSP Bluetooth**. This repository archives the evidence-based findings and serves as a **help-wanted** hub for anyone with Qualcomm/AOSP Bluetooth and Frida experience.

---

## 🔍 Key Findings (evidence-based)

The `multi_a2dp` feature **does not exist** in RedMagic:

| Check | Mi17 | RedMagic 11 Pro |
|---|---|---|
| `multi_a2dp` in `libbluetooth_jni.so` | 9 | **0** |
| `enable_multi_a2dp` string | 2 | **0** |
| `MultiA2dp` in Bluetooth.apk dex | present | **0** |
| `splita2dp` string | 2 | 2 ✅ |

The core problem — **two different codebases:**

* **RedMagic** = stock **AOSP Bluetooth**
  → `packages/modules/Bluetooth/.../btif_av.cc`
* **Mi17** = Xiaomi's fork **MiuiBluetooth**
  → `packages/modules/MiuiBluetooth/.../btif_av.cc`

---

## 🧠 Mi17 `multi_a2dp` architecture (reverse-engineered)

A "capability chain" of three interdependent functions:

* `0x70ec14` — multi-a2dp/split capability check
  (mode-query fn + flag byte at `0xe4e0a0`, modes 1/2/3)
* `0x62ebe0` — second gate (flag at `+0x9`, calls `0x70ec14`)
* `0x62dfc0` — peer-slot resolver (BD-addr linked-list lookup)

Uses peer concepts: `IsActivePeer()`, `IsSlavePeer()`,
`is_multicast_enable`, `ActivePeerAddress`,
`FindPeerByHandle`, `DeepCopy`.

---

## 🧩 RedMagic candidates (string-adjacency, NOT symbol-verified)

Derived from log string + `adrp` during disassembly. Treat as
**candidates only** — no symbol table confirmation.

```text
btif_av_source_set_active_device       0x5FDC3C
btif_av_stream_start                   0x5FE8E4
btif_av_stream_start_with_latency      0x5FE9A4
btif_av_stream_stop                    0x5FEB48
btif_av_stream_suspend                 0x5FEC40
btif_av_stream_start_offload           0x5FECE0
btif_av_handle_bta_av_event            0x60233C
btif_a2dp_source_read_callback         0x5ED6DC
btif_a2dp_source_enqueue_callback      0x5ED80C
bt_a2dp_source_worker_thread           0x5EE8D8
SetActivePeer                          0x5AF6D8 / 0x5F02B8 / 0x5F24BC
GetPeerEncoderParameters               0x5AC568
⚠️ Different builds — addresses do NOT map across.
(Both ELFs have VA == file offset in LOAD segments.)

❌ What was tried (all failed — do NOT repeat)
Disabling offload → failed 3×, pal_stream_open -19,
audio falls back to speaker, HAL crashes.
Guessed struct offsets (BtifAvEvent, tBTA_AV_SCB)
→ BT crash-loop (btif_av_handle_event+2220, fault 0x8).
💡 The one unexplored (low-risk) lead
libbluetooth_jni.so in RedMagic contains the splita2dp
string (×2) — same count as Mi17. This hints Qualcomm's
split-A2DP encode infrastructure may still be compiled in,
just not activated/managed (multi-peer layer missing).

Open question: is RedMagic's splita2dp code actually
functional (needs the right persist.* prop), or dead?

🙏 What we need help with
Confirm RedMagic's splita2dp code path (where it
lives, what prop/flag gates it).
A safe way to enable it WITHOUT crashing — offload
must stay ON (aptX Adaptive / DSP preserved).
Anyone who has done a similar AOSP Bluetooth multi-A2DP
port on Snapdragon 8 Elite / Android 16.
🛠️ Requirements for a real port
Live peer-slot struct offset verification via Frida
(NO guessing).
Build a multi-peer state machine in RedMagic's AOSP stack
from scratch.
Separately verify/instrument RedMagic's splita2dp.
📂 Context
Device:    RedMagic 11 Pro (NX809J) · Android 16
SoC:       Snapdragon 8 Elite Gen 5
Root:      Magisk + LSPosed available
Tooling:   llvm-objdump, pyelftools, JADX (dex)
📦 This repo is a snapshot of findings; originally extracted
binaries were removed from disk.

⚠️ Disclaimer & No Liability
Use at your own risk.
Developer accepts NO responsibility for bricked devices,
damaged hardware, voided warranties, or any other consequences
arising from the use of this repository or any released modules.
This project is an independent research effort and is not
affiliated with Xiaomi, Nubia/RedMagic, or Google.
Author: Clenix / Kahraman (KahramanEdit)
Made with 🔧 and too much objdump

```
