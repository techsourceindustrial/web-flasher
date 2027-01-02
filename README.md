# TechSource ESP32 Web Flasher

Flash TechSource ESP32 firmware straight from the browser with
[ESP Web Tools](https://esphome.github.io/esp-web-tools/) and Web Serial:
open the page, connect the board over USB, pick the project, choose the
serial port, press **Install**.

Live at [techsourceindustrial.pl/esp32](https://techsourceindustrial.pl/esp32/)
and mirrored on GitHub Pages from this repository.

## Firmware on the page

| Project | Board | Manifest | Source |
|---|---|---|---|
| Remote ID Receiver — Node ESP32-S3 v1.3 | ESP32-S3 | `manifest-rid-node.json` | [remote-id-receiver](https://github.com/techsourceindustrial/remote-id-receiver) |
| Home Listening Station — Gateway ESP32 v2.12 | ESP32 (4 MB) + CC1101/nRF905/AHT20+BMP280 | `manifest-gateway-esp32.json` | [remote-id-receiver](https://github.com/techsourceindustrial/remote-id-receiver) |
| Remote ID Receiver — Gateway CYD (legacy) | CYD ESP32 (ESP32-2432S028) | `manifest-rid-gateway.json` | [remote-id-receiver](https://github.com/techsourceindustrial/remote-id-receiver) |
| TechSource CYD Dashboard | CYD ESP32 (ESP32-2432S028) | `manifest-techsource-cyd.json` | [techsource-cyd](https://github.com/techsourceindustrial/techsource-cyd) |

Factory images live in `firmware/` and are flashed at offset `0x0`
(bootloader + partition table + app in one file).

## Requirements

- Desktop **Chrome** or **Edge** (Web Serial). No phones, Safari or Firefox.
- A USB data cable; close other programs holding the serial port.
- Back up the board's flash before overwriting it if you may want the old
  firmware back (esptool `read-flash`).

## Adding another project

1. Build a factory image (`firmware.factory.bin` from PlatformIO, or merge
   bootloader/partitions/app with esptool `merge_bin`) and put it in
   `firmware/<name>.factory.bin`.
2. Add `manifest-<name>.json`:
   ```json
   {"name": "Project name", "version": "1.0", "new_install_prompt_erase": true,
    "builds": [{"chipFamily": "ESP32-S3",
                "parts": [{"path": "firmware/<name>.factory.bin", "offset": 0}]}]}
   ```
   Use the right `chipFamily` (`ESP32`, `ESP32-S3`, `ESP32-C3`, ...).
3. Add a card in `index.html` (and `wordpress-embed.html`) with
   `<esp-web-install-button manifest="manifest-<name>.json">`.
4. Deploy: GitHub Pages serves this repo as-is (`.nojekyll` included);
   on techsourceindustrial.pl the same files go under `/esp32/`, and
   `wordpress-embed.html` can be pasted into a WordPress Custom HTML block
   as the "ESP32" page content.

All paths in `index.html` and the manifests are relative, so the page works
both on GitHub Pages and under `/esp32/` on the main site.

## License

MIT, Copyright (c) 2027 TechSource. ESP Web Tools is a project of the
ESPHome / Open Home Foundation team, loaded from CDN.

---

## Polski

Strona wgrywania firmware ESP32 prosto z przeglądarki (ESP Web Tools +
Web Serial): otwórz stronę, podłącz płytkę USB, wybierz projekt, wskaż port
i kliknij Install. Działa w Chrome/Edge na komputerze, nie na telefonie.
Przed nadpisaniem płytki zrób kopię jej flasha. Nowy projekt dodajesz przez
obraz factory w `firmware/`, manifest JSON i kartę w `index.html`.
