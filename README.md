<div align="center">

# 🎮 RedMagic 11 Pro — Dual A2DP Port

**Xiaomi Mi17 `multi_a2dp` → RedMagic 11 Pro (NX809J) feature port (research notes)**

[![Android](https://img.shields.io/badge/Android-16-3DDC84?style=for-the-badge&logo=android&logoColor=white)](#)
[![SoC](https://img.shields.io/badge/SoC-Snapdragon%208%20Elite%20Gen%205-FF6C37?style=for-the-badge&logo=qualcomm&logoColor=white)](#)
[![Status](https://img.shields.io/badge/Status-ARCHIVED%20%2F%20Help%20Wanted-red?style=for-the-badge)](#what-we-need-help-with)
[![Stack](https://img.shields.io/badge/Stack-Magisk%20%2B%20LSPosed%20%2B%20Frida-blueviolet?style=for-the-badge)](#context)
[![Author](https://img.shields.io/badge/Author-Clenix%20%2F%20Kahraman-111827?style=for-the-badge)](https://github.com/KahramanEdit)

</div>

---

## 📌 Overview

**Dual A2DP Port** is a research project aiming to enable **simultaneous playback of the same music on
two Bluetooth A2DP devices** on the **RedMagic 11 Pro (NX809J)** — a feature natively present on the
**Xiaomi 17 (Mi17, "nezha")**.

Both devices share the same SoC class (Snapdragon 8 Elite Gen 5), but the feature is not a simple
"copy a few functions" task: Mi17 ships its own Bluetooth fork, while RedMagic uses stock AOSP
Bluetooth. This repository archives the findings and serves as a **help-wanted** hub for anyone with
Qualcomm/AOSP Bluetooth and Frida experience.

---

## 🔍 Key Findings

The `multi_a2dp` feature **does not exist** in RedMagic's Bluetooth stack:

| Check | Mi17 | RedMagic 11 Pro |
|---|---|---|
| multi-A2DP feature present in Bluetooth native library | yes | **no** |
| `enable_multi_a2dp` string | present | **absent** |
| `MultiA2dp` classes in Bluetooth.apk | present | **absent** |
| split-A2DP string | present | present ✅ |

The core problem — **two different codebases:**

* **RedMagic** = stock **AOSP Bluetooth**
* **Mi17** = Xiaomi's own Bluetooth fork

---

## 🧠 Mi17 `multi_a2dp` architecture (reverse-engineered)

A "capability chain" of three interdependent functions (a capability check, a second gate and a
peer-slot resolver), plus a set of peer concepts: active/slave peer, multicast enable, active peer
address, peer lookup by handle, deep copy.

So the multi-peer layer is a meaningful amount of state-machine code, not one flag.

---

## 🧩 RedMagic candidates

A handful of candidate A2DP stream-control functions were identified during disassembly (different
builds — offsets do NOT carry over to another firmware). They are **candidates only**, not verified
symbols.

### ❌ What was tried (all failed — do NOT repeat)

Disabling audio offload → failed 3×, audio falls back to speaker, HAL crashes.
Guessing struct offsets → Bluetooth crash-loop.
Guessing is not the way: the peer-slot layout has to be verified live first.

### 💡 The one unexplored (low-risk) lead

RedMagic's Bluetooth native library does contain the split-A2DP string, same count as Mi17. This
hints that Qualcomm's split-A2DP encode infrastructure may still be compiled in, just not
activated/managed (the multi-peer layer is missing).

Open question: is RedMagic's split-A2DP code actually functional (needs the right system property),
or dead?

---

## 🙏 What we need help with

- Confirm RedMagic's split-A2DP code path (where it lives, what flag gates it).
- A safe way to enable it **without crashing** — audio offload must stay ON (aptX Adaptive / DSP
  preserved).
- Anyone who has done a similar AOSP Bluetooth multi-A2DP port on Snapdragon 8 Elite / Android 16.

---

## 🛠️ Requirements for a real port

- Live peer-slot verification via Frida (no guessing).
- Build a multi-peer state machine in RedMagic's AOSP stack from scratch.
- Separately verify/instrument RedMagic's split-A2DP path.

---

## 📂 Context

```text
Device:    RedMagic 11 Pro (NX809J) · Android 16
SoC:       Snapdragon 8 Elite Gen 5
Root:      Magisk + LSPosed available
Tooling:   disassembler, ELF tooling, JADX
```

This repo is a snapshot of findings; originally extracted binaries were removed from disk.

---

## ⚠️ Disclaimer & No Liability

**Use at your own risk.**

Developer accepts **NO responsibility** for bricked devices, damaged hardware, voided warranties, or
any other consequences arising from the use of this repository or any released modules.

This project is an independent research effort and is not affiliated with Xiaomi, Nubia/RedMagic,
or Google.

**Author:** Clenix / Kahraman ([KahramanEdit](https://github.com/KahramanEdit))
