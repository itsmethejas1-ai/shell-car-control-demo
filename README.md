# Shell Racing Legends — Live BLE Control

A Bluefy-friendly browser controller for supported Shell Racing Legends 1:41 cars.

## Supported control protocol

- Bluetooth name: usually `SL-SF90 Spider`, `SL-SF90 Spider N`, or another `SL-...` name
- Service: `0000fff0-0000-1000-8000-00805f9b34fb`
- Control characteristic: `0000fff1-0000-1000-8000-00805f9b34fb`
- Status: `0000fff2-0000-1000-8000-00805f9b34fb`
- Battery: `0000180f-...` / `00002a19-...`
- Packet every 50 ms:

```text
[mode, forward, reverse, left, right, lights, turbo, donut]
```

## Controls

The page sends real BLE packets to the car: forward/reverse, steering, headlights, turbo, mode, and donut. Hold the driving buttons while pressing. Close the Shell Racing Legends app before connecting; a BLE toy generally allows only one active controller.

## Live speed display

A real speed sensor is not exposed by this protocol. The `240 km/h` and `300 km/h` display values are interface values for normal/turbo display and are not measured road speed.

## Browser

Use **Bluefy** on iOS or a browser with Web Bluetooth support on another device. Bluetooth requires HTTPS and the page URL must be opened directly by the user.

## Public repository

https://github.com/itsmethejas1-ai/shell-car-control-demo
