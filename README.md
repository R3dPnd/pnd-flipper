# pnd-flipper

## Flipper Capabilities

- RFID/NFC reading & emulation (low‑frequency and high‑frequency tags)
- Sub‑1GHz radio protocols (garage doors, sensors, remotes — not encrypted systems)
- Infrared remote control
- GPIO pins for hardware tinkering
- Bluetooth LE interactions
- BadUSB (keyboard emulation)

### RFID/NFC



Your computer can do this with:

- A USB NFC reader/writer (e.g., ACR122U)
- Software like libnfc or vendor tools

Limitations:  
Computers can’t easily emulate low‑frequency RFID (125kHz) without specialized hardware.