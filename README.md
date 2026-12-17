# AQI 2.0: Wireless Air Quality Monitor

Portable sensor monitor with its own Wi-Fi access point and a local browser dashboard.

**Technical study** · ESP32, local networking, JavaScript

## Scope and contribution

Standalone environmental monitoring prototype with a locally served dashboard.

## System architecture

```text
Environmental sensor readings → ESP32 acquisition → local Wi-Fi AP + HTTP endpoint → browser dashboard
```

## How it was built and checked

1. Sample particulate and environmental signals and expose recent values on a local endpoint.
2. Connect directly to the ESP32-hosted Wi-Fi network and read the dashboard without an external router.
3. Separate raw measurements and sensor-derived estimates from reference-grade official AQI.

## Results and limitations

Demonstrated browser-based local monitoring. No claim of regulatory-grade calibration or certified AQI.

## Contents

| Path | Purpose |
| --- | --- |
| [`docs/architecture.md`](docs/architecture.md) | Engineering details and validation boundary |
| [`media/README.md`](media/README.md) | Project-specific evidence index |

**Source status:** This is a project write-up. The original implementation has not been verified for public release, so this repository does not provide flashable firmware or runnable source.
