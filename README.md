## Firmware update and flashing instructions

To reduce Bluetooth latency, the keyboard requests a 7.5 ms connection interval first, then 11.25 ms and 15 ms if needed. The host determines the actual interval. Both press and release debounce default to **3 ms**. Hold MO1 on the left half for 3 seconds to see the negotiated interval and peripheral latency (P) on the left display. Release MO1 to return to the normal screen.

**Back up your custom keymap and settings first.** Resetting clears saved settings and Bluetooth pairings. To apply the new defaults, use one firmware package for your model and branch and follow these steps in order.

1. Flash the same `settings_reset` firmware to each half. Wait for both resets to finish.
2. Flash the file containing `left` to the left half and the file containing `right` to the right half.
3. Restart both halves, forget the old pairing on your computer or phone, and pair again. Keep debounce at 3 ms when restoring custom settings.

You can now remap keys over Bluetooth in **DYA Studio**. Bluetooth transfers are slower, so loading and saving settings can take longer. Wait for each operation to finish before disconnecting. **For faster editing, connect the left half via a USB data cable.**

---

## DYA Studio over Bluetooth

1. Pair the keyboard, select Bluetooth output and choose Bluetooth in [DYA Studio](https://studio.dya.cormoran.works/). Neither USB nor BLE requires an unlock key.
2. The left central advertises for 60 seconds when BLE becomes the active output. To advertise again, hold left L1 and tap **D**. This replaces the transparent D binding on L1. An existing session can continue after the window ends.
3. Firmware rejects Studio profile changes over BLE. The page may show a failed switch. Select USB output and connect Studio over USB to switch profiles from the page. Hardware profile keys still work. Save before switching.

Use trusted hosts only. The timer controls discovery and does not lock the editor.

---

# Debounce Adjustment

**Last updated: 2026/12/22**

The default debounce value is **3 ms** and can be adjusted from **1 to 20 ms**. **A smaller value lowers key response latency, but places higher demands on the mechanical performance of the switches**: noisy or slow switches may chatter, double-type or miss presses at very low values, in which case the debounce time should be increased; with good switches you can try 1–3 ms. The value is persisted across reboots and synced to both halves.

### With keys (layer 1)

- Hold layer 1 with `&mo 1`.
- On layer 1, the default-layer **Ctrl** position on the bottom row (2nd key from the left) is `Debounce -` (1 ms down per press).
- The default-layer **Win** position on the bottom row (3rd key from the left) is `Debounce +` (1 ms up per press).
- Values clamp at 1 ms and 20 ms. `Debounce -` and `Debounce +` also appear under the Misc category in DYA Studio's keymap editor.

### With DYA Studio

1. Flash the firmware with this feature and connect the keyboard over USB or Bluetooth.
2. Open DYA Studio and go to the **Settings** tab.
3. Expand **Advanced Settings** below Power Management.
4. Expand the `debounce` section and edit `ms` (1–20). The value is written to RAM first.
5. Click **Save** in the `debounce` section to persist it to flash; **Discard** reverts unsaved edits and **Reset** restores the default 3 ms.
6. If the list is empty, click **Reload** in Advanced Settings. If `debounce` is still missing, make sure the latest firmware with the registered `debounce` custom subsystem is flashed.

> The `debounce` section has Central / Peripheral sources. Editing Central or using the keys syncs to the other half automatically; editing only Peripheral changes the peripheral half alone.

---

# Update List

## Changelog

- 2024/12/21
  1. Added zmk-studio support (just refresh the left half to use).
- 2024/10/24
  1. Changed power mode — reduced power consumption.  
  2. Fixed automatic RGB power-off feature.
- 2025/03/30
  - Added 1-hour sleep entry time.  
  - Increased debounce time.  
  - Optimized post-sleep power consumption.
- 2025/08/22
  1. Updated soft off: press and hold Q + S + Z for 2 seconds to enter deep sleep; keyboard cannot be woken by keys while in this state — useful when carrying the keyboard. Reactivate by pressing the reset switch once.  
  2. Updated low-profile Sofle and Corne cases this month: thicker frame and bottom plate, adjusted reset-switch opening so the reset switch is easy to press. Still designing a version with a tilted stand. Note: the PCB has reserved headers for expanded I/O — will test usage.  
  3. Removed GIF animation on the right-half keyboard screen to significantly reduce right-half power consumption.

> If your keyboard was updated before 2025/08/22, please update to the latest firmware.

# Contact Me

For 3D printed model files or any issues and malfunctions with the keyboard, please contact 380465425@qq.com

# Sofle Keymap

<img src="keymap-drawer/eyelash_sofle.svg" >
