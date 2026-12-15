# Astronaut – Firmware

Fertige Firmware für den Desktop-Roboter „Astronaut“ (Seeed XIAO ESP32-S3 Sense, rundes GC9A01-Display, 4 × SCS0009-Servos, OV5640-Kamera).

**Aufspielen im Browser (Chrome oder Edge):** https://prod-byte.github.io/astronaut-firmware/

| Datei | wofür |
|---|---|
| `astronaut-komplett.bin` | Erstinstallation ab Adresse 0x0 (Bootloader, Partitionen, Programm) – nutzt der Web-Flasher |
| `firmware.bin` | nur das Programm, für Updates per WLAN |
| `version.json` | Version, Datum, MD5 |

Hier liegen nur fertige Dateien, der Quellcode ist nicht öffentlich.
