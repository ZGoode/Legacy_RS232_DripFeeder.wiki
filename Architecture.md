# Architecture

```mermaid
flowchart LR
  W[Windows WPF] --> D[DiscoveryService]
  W --> A[DeviceApiClient]
  W --> Q[TransferQueue]
  P[DeviceProtocolEngine] --> R[Rs232ApiClient]
  A --> H[ESP32 HTTP server]
  Q --> A
  R --> H
  H --> S[SD/FATFS + CRC cache]
  H --> U[UART1 / RS232]
  H --> O[OTA partitions]
  H --> N[NVS settings]
```

## Firmware lifecycle

Firmware initializes NVS and peripherals, tries Ethernet, then starts Wi-Fi/provisioning only if Ethernet is unusable. After choosing an active interface, it initializes SD and CRC maintenance, arms Network Fallback, starts HTTP, and advertises mDNS.

```mermaid
flowchart TD
 A[Startup] --> B[Initialize peripherals]
 B --> C[Ethernet]
 C --> D{Link and IP?}
 D -->|yes| E[Ethernet active]
 D -->|no| F[Wi-Fi / primary saved credential]
 F --> G{Connected?}
 G -->|yes| H[Wi-Fi active]
 G -->|no| I[Open provisioning AP]
 E --> J[SD + CRC cache + fallback + HTTP + mDNS]
 H --> J
```

## Concurrency and ownership

Firmware contains task/event paths for CRC maintenance, RS232 processing, status behavior, network fallback, and HTTP servicing. Ethernet and SD share SPI. In Windows, `TransferQueue` uses locked state and one normal active transfer per device. The text editor is a separate direct-transfer path.

OLED and buttons are outside the main control path: their setup is present, but a display or local input UI is not established.
