
> Note: different builds, addresses do **NOT** map across.
> (Both ELFs have `VA == file offset` in LOAD segments.)

---

## ❌ What was tried (all failed — do NOT repeat)

1. **Disabling offload** → failed 3 times, `pal_stream_open -19`,
   audio falls back to speaker, HAL crashes.
2. **Guessed struct offsets** (BtifAvEvent, tBTA_AV_SCB)
   → BT crash-loop (`btif_av_handle_event+2220`, fault `0x8`).

---

## 💡 The one unexplored (low-risk) lead

`libbluetooth_jni.so` in **RedMagic contains the
`splita2dp` string (×2)** — same count as Mi17.

This hints Qualcomm's split-A2DP *encode* infrastructure
may still be compiled in, just **not activated/managed**.

**Open question:** is RedMagic's `splita2dp` code actually
functional (needs the right `persist.*` prop), or dead?

---

## 🙏 What we need help with

1. **Confirm RedMagic's `splita2dp` code path**
   (where it lives, what prop/flag gates it).
2. **A safe way to enable it** WITHOUT crashing —
   offload must stay ON (aptX Adaptive / DSP preserved).
3. Anyone who has done a similar **AOSP Bluetooth
   multi-A2DP** port on Snapdragon 8 Elite / Android 16.

---

## 🛠️ Requirements for a real port

- Live peer-slot struct offset verification via **Frida**
  (NO guessing).
- Build a multi-peer state machine in RedMagic's AOSP
  stack from scratch.
- Separately verify/instrument RedMagic's `splita2dp`.

---

## 📦 Context

- Rooted (Magisk) + LSPosed available.
- Tooling used: `llvm-objdump`, `pyelftools`, JADX (dex).
- Snapshot of findings; extracted binaries removed from disk.

---

## ⚠️ Disclaimer & No Liability

This project is for **research and educational purposes** only.
Use at your own risk. The developer accepts **NO responsibility**
for bricked devices, damaged hardware, voided warranties,
or any other consequences arising from the use of this
repository or any released modules.

**Author:** Clenix / Kahraman

---

<div align="center">

Made with 🔧 and too much `objdump`

</div>
