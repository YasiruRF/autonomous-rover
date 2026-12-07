# MXEN2003 — ATmega2560 Embedded Systems Project

> **Academic Integrity Notice:** This is university coursework (MXEN2003 Microcontroller Project). Do not copy or submit any part of it. You may view it and reference it with proper attribution to Yasiru Fernando.

An embedded C **PlatformIO** project for the **ATmega2560** microcontroller (`megaatmega2560`), featuring modular hardware drivers (`src/`, `lib/`) for serial communication, ADC sampling, millisecond timing, and HD44780 LCD interfacing.

---

## Tech Stack

- **MCU**: Microchip ATmega2560
- **Language**: Embedded C (AVR-libc)
- **Build System**: PlatformIO (VS Code)

---

## How to Build & Upload

1. Open the project folder in **VS Code** with the **PlatformIO IDE** extension installed.
2. Update the upload/monitor port in `platformio.ini` if needed (default `/dev/ttyACM0`, `115200` baud).
3. Build and flash:
   ```bash
   pio run -t upload
   ```

---

## License

All Rights Reserved — see [LICENSE](LICENSE).
