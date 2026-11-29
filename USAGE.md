# Pixel IMS — Setup & Activation Guide

Pixel IMS enables **VoLTE / VoNR (5G voice) / VoWiFi** on Pixel phones whose carrier
config ships these disabled (e.g. some networks in mainland China). It works by applying a
**non-persistent `CarrierConfig` override**. Because the override is cleared on reboot, the
app re-applies it automatically on every boot.

To do this the app needs **shell-level permission once**. There are two ways to grant it.
Both drive the *same* built-in mechanism — the app's `BrokerInstrumentation`, run with the
shell identity, which calls `CarrierConfigManager.overrideConfig(...)`. **No part of the app
is modified by either method.**

## Requirements

- **Developer options** enabled on the phone.
- Method A: phone connected to **Wi-Fi**.
- Method B: a computer with **`adb`** (Android platform-tools), **USB debugging** enabled and
  authorized ("Always allow from this computer").

---

## Method A — In the app, via Wireless debugging (no computer)

This is the path that also gives you **automatic re-apply after reboot**.

1. Put the phone on **Wi-Fi**.
2. Open **Pixel IMS** → tap **Open wireless debugging**.
3. In system settings, turn **Wireless debugging** ON → tap **Pair device with pairing code**
   (a 6-digit code appears — leave that dialog open).
4. Pull down the **notification shade** → open the **Pixel IMS** notification → tap
   **Enter pairing code** → type the 6-digit code and send.
   (This is why the app asks for the *notifications* permission — grant it.)
5. When you see **"Paired successfully!"**, the controls unlock.
6. Make sure **VoLTE** (and optionally **5G calling / VoNR** and **Wi-Fi calling / VoWiFi**)
   are ON → turn on **Apply on boot** → tap **Apply**.
7. **Leave Wireless debugging ON and Apply on boot ON.** Both are required for the app to
   re-apply the override by itself after a reboot.

---

## Method B — One command over USB (fastest, needs a computer)

Use this to activate immediately (e.g. the first time, before you've paired wireless
debugging). With the phone connected over USB and debugging authorized:

```sh
adb shell pm grant com.takaisaisei.pixelims android.permission.WRITE_SECURE_SETTINGS
adb shell pm grant com.takaisaisei.pixelims android.permission.READ_PHONE_STATE
adb shell am start -n com.takaisaisei.pixelims/.MainActivity
adb shell am instrument -w -e clear false -e slot 0 -e notify false \
  com.takaisaisei.pixelims/com.takaisaisei.pixelims.BrokerInstrumentation
```

- `-e slot 0` = **SIM 1**, `-e slot 1` = **SIM 2**.
- `-e clear true` (instead of `false`) **restores the carrier defaults** for that slot.
- Start `MainActivity` first: running `am instrument` with `--no-restart` on a process that
  isn't already running throws a `NullPointerException`
  (`setActiveInstrumentation` on a null `ProcessRecord`), so this guide omits `--no-restart`.

This applies the override **right away**, but it does **not** survive a reboot on its own.
For reboot persistence, still do **Method A once** so the app's boot worker can re-apply.

---

## Notes

- **~1–2 min gap after each reboot:** the boot worker waits for **Wi-Fi** (wireless debugging
  needs it), then re-applies. Until then VoLTE is not up yet — this is expected.
- Without **Wi-Fi** after boot (and without root), there is no way to re-apply earlier.
- The override is **non-persistent by design**; nothing is written to system partitions.
- The app is the unmodified upstream source; the only repo change from upstream is the
  signing wiring in `.github/workflows/build.yml` (so CI can produce a release signed with
  your own key — see `BUILD_CI.md`).

## Verify it's applied

Windows:

```bat
adb shell dumpsys carrier_config | findstr /i "carrier_volte_available_bool vonr_enabled_bool carrier_wfc_ims_available_bool"
```

Linux / macOS:

```sh
adb shell dumpsys carrier_config | grep -iE "carrier_volte_available_bool|vonr_enabled_bool|carrier_wfc_ims_available_bool"
```

A `= true` in the override block means it's applied. Then place a test call to confirm.
