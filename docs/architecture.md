# Architecture and validation

## Signal flow

```text
Environmental sensor readings → ESP32 acquisition → local Wi-Fi AP + HTTP endpoint → browser dashboard
```

## Implementation notes

- Sample particulate and environmental signals and expose recent values on a local endpoint.
- Connect directly to the ESP32-hosted Wi-Fi network and read the dashboard without an external router.
- Separate raw measurements and sensor-derived estimates from reference-grade official AQI.

## Evidence and constraints

Demonstrated browser-based local monitoring. No claim of regulatory-grade calibration or certified AQI.

Exact wiring, firmware revisions and run commands should be documented against the original implementation before labeling the project reproducible. Do not assume values from similar builds.