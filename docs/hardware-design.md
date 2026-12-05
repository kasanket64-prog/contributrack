# Hardware concept

ContribuTrack was conceived as a portable IoT device paired with a group-activity dashboard. The original design presentation specifies a camera (ESP32-CAM), microphone, NodeMCU/ESP8266 or ESP32 controller, MPU6050 motion sensor, OLED status display and rechargeable 18650 battery.

```mermaid
flowchart LR
    C[Camera] --> M[Controller]
    A[Microphone] --> M
    S[Motion sensor] --> M
    M --> O[OLED display]
    M -.-> W[Wi-Fi telemetry interface]
    W -.-> B[Web application backend]
```

Dashed connections indicate proposed hardware integration, not verified physical operation. The existing software includes a device simulator; hardware firmware, wiring, power management and end-to-end physical device testing remain to be established.

The design calls for manual session initiation and recovery of an existing session after power interruption rather than automatically creating a new session. These are intended device requirements, not verified firmware behavior.

## Validation requirements

Confirm the controller choice, enclosure dimensions, electrical design, component costs, battery safety and measured endurance before publishing hardware specifications as final. The original materials give differing enclosure dimensions. The proposed INR 3,000 cost is an estimate, not a validated bill of materials. Camera and microphone collection requires informed permission, minimization and appropriate retention controls.
