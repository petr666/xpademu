# xpademu

A lightweight tool (and background service) that translates any generic physical gamepad into a virtual Microsoft Xbox 360 controller using `evdev` and `inotify`.

## Why `xpademu`?

* **Steam Input isn't always an option** (non-Steam games, standalone emulators, native apps).
* **Native Xbox support just works** out-of-the-box in most modern games if a compatible controller is present.
* **Existing tools have issues with:** 
  * bluetooth reconnection and device drop issues.
  * mapping of digital buttons to analog axes (essential for cheap gamepads with digital shoulder buttons instead of analog triggers).
  * mapping of some extra gamepad buttons (e.g. to the Xbox Guide button).
  * rumble support.
* **Device Masking:** Unlike other tools that leave underlying device nodes exposed, `xpademu` creates a permanent virtual Xbox pad and actively unlinks the physical device's original `eventX` and `jsX` nodes from `/dev/input/`. This prevents games from accidentally grabbing the raw physical device instead of the mock controller, eliminating random control conflicts and disconnection bugs.
* **Rumble support:** `xpademu` supports passthrough of rumble effects, ensures rumble works also on reconnect, and additionally allows configuring rumble via `hidraw` on controllers not directly supporting `FF_RUMBLE` evdev event.

> *Disclaimer:* While built to solve real pain points, this project was also made for fun. And frankly, it was faster to hack it together (with some help of Gemini) than spending hours searching for a tool that got everything right or trying to fix them :o)

## Preparing Configuration Files

`xpademu` uses JSON configuration files. Each configuration file represents **one emulated virtual Xbox 360 controller**. You can run multiple configuration files simultaneously using the same `xpademu` instance to create multiple independent virtual Xbox controllers.

Furthermore, a **single configuration file can contain multiple physical devices** mapped into that same virtual Xbox controller. This allows you to combine split inputs (such as a custom arcade stick layout or a separate throttle and wheel) into a unified virtual pad.

Device to be mapped (attribute `device` in config file) can be either identified simply by its name (obtainable e.g. as `cat /sys/class/input/eventX/device/name`), or by a unique id obtainable as `cat /sys/class/input/eventX/device/uniq`, which is usable in case you have connected multiple devices of exactly the same type.

Some configuration examples can be found [**here**](examples). Names of inputs and ranges for the device axes to be mapped can be found, for example, using the [`evtest`](https://github.com/freedesktop-unofficial-mirror/evtest) tool.

### Access Configuration

* **`exclusive`** (`true`): Grabs exclusive `evdev` access (`EVIOCGRAB`) to the input device when `true`; opens in passthrough mode when `false`.
* **`mask`** (`true`): Unlinks the device's `/dev/input/event*` node and any associated `/dev/input/js*` node on connect so other apps don't see the raw device directly.

### Controls Mapping

Device inputs are mapped to virtual Xbox 360 (`evdev`) axes and buttons using `axes` and `buttons` lists in the device config.

* **`axes`**: List of axis mappings from source `evdev` `ABS_*` codes to target `ABS_*` codes (`ABS_HAT0X`/`ABS_HAT0Y` pass raw values through; others scale and clamp to `0..255` for `ABS_Z`/`ABS_RZ` or `-32767..32767` otherwise):
  * **`name`**: Source `evdev` absolute axis name (e.g., `"ABS_X"`).
  * **`target`**: Target Xbox `evdev` axis name (e.g., `"ABS_X"`, `"ABS_Z"`).
  * **`min`** / **`max`**: Source axis range bounds.
  * **`neutral`**: Source axis inactive value (defaults to midpoint of `min` and `max` for thumbsticks; needs to be explicitly set for triggers, typically `0`).
  * **`invert`** (`false`): Reverses the axis direction (for devices reporting e.g. pedals or a Y axis the opposite way). `neutral` is given in the device's original (non-inverted) values.
  * **`deadzone`** (`0`): Deadzone around `neutral`. Set to `1` for gamepads with lower resolution axes to avoid non-zero neutral value caused by rounding issues.
* **`buttons`**: List of button/key mappings from source `evdev` `KEY_*`/`BTN_*` codes to target `BTN_*` (digital) or `ABS_*` (analog) codes:
  * **`name`**: Source `evdev` key or button name (e.g., `"BTN_A"`).
  * **`target`**: Target Xbox `evdev` `BTN_*` or `ABS_*` name (targets starting with `"ABS_"` emit `0` or max axis value on press).

### Rumble Configuration

Rumble is automatically forwarded to devices supporting `FF_RUMBLE`. To disable rumble, or to use `hidraw` for devices not supporting `FF_RUMBLE`, use `rumble` section in the device config.

* **`enabled`** (`true`): Enables or disables rumble forwarding for the device.
* **`hidraw`** (disabled): Fallback `hidraw` motor packet settings used when the device lacks `FF_RUMBLE`.
  * **`header`** (`[]`): Rumble feature header (integers or hex strings like `"0x01"`) prepended before the two motor bytes.
  * **`weak_max`** (`255`) / **`weak_min`** (`1`) / **`weak_off`** (`0`): Clamped `0–255` scaling bounds and off value for the weak motor.
  * **`strong_max`** (`255`) / **`strong_min`** (`1`) / **`strong_off`** (`0`): Clamped `0–255` scaling bounds and off value for the strong motor.
  * **`swap_motors`** (`false`): Swaps motor byte order to `(strong, weak)` instead of `(weak, strong)`.
  * **`max_before_off`** (`false`): Whenever a packet has a zeroed motor byte (including the off packet), first sends the same packet with `0xFF` in place of each zeroed byte (needed for some devices to actually turn the motor off).

## Usage

When started, `xpademu` immediately creates a fake Xbox controller device and waits for configured device(s) to be connected.

When a device disconnects, the Xbox controller device is not removed and `xpademu` is just waiting again for reconnection of the device.

### 1. Direct Execution
Run the script directly by passing your JSON configuration file(s):

```bash
sudo xpademu <config1.json> [<config2.json> ...]
```

### 2. Systemd Service Integration
`xpademu` integrates with systemd to run automatically in the background:

```bash
# Enable and start the service
sudo systemctl enable --now xpademu.service

# View xpademu logs
sudo journalctl -u xpademu.service -f
```

Configuration is loaded from `/etc/xpademu.d/*.json`.

## Maintenance & Contributions

This project serves my personal setup needs as is. 

* If you want changes, please submit a merge request with a patch.
* Alternatively, feel free to fork it, or just tweak it in place for your needs - after all, it is just a simple Python script ;o)

## License

Licensed under the [GNU General Public License v3.0 or later](LICENSE).
