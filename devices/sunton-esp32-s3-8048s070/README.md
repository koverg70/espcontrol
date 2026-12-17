# Sunton ESP32-S3 8048S070 (experimental)

Experimental ESPControl port for the 7-inch Sunton 8048S070 / 8048S070C
800x480 RGB panel with GT911 touch.

This is not an official EspControl target. It reuses the 7-inch, 15-slot
EspControl UI wiring from the Guition JC1060P470 package, but replaces the
hardware layer with the Sunton ESP32-S3 RGB display, GT911 touchscreen, and
backlight pins.

## Usage

From this repository root:

```bash
esphome config devices/sunton-esp32-s3-8048s070/esphome.yaml
esphome run devices/sunton-esp32-s3-8048s070/esphome.yaml
```

Keep `wifi_ssid` and `wifi_password` in your ESPHome `secrets.yaml`.

## Notes

- Firmware updates are disabled in the starter YAML because this is not in the
  official EspControl release manifest.
- The GT911 touch orientation may need `mirror_x` / `mirror_y` adjustments for
  your exact panel revision.
- If the image is shifted, flickers, or colors are wrong, tune the RGB timing,
  `invert_colors`, or `pclk_frequency` in `device/device.yaml`.
