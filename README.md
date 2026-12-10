# MKLoRaWANPIR (LW007-PIR) — React Native App

React Native cross-platform configuration app (iOS + Android) for the **LW007-PIR** device. The BLE SDK and page structure are ported from the native iOS module `MKLoRaWAN-PIR`.

| Item | Value |
| --- | --- |
| Product | LW007-PIR |
| Protocol | LW007 protocol V1.2.1 (20251013) |
| RN project | `MKLoRaWANPIR` |
| SDK prefix | `PIR` (`mk_pir_*`) |
| Scan service UUID | `AA05` |
| Command characteristic | `AA05` (params) / `AA06` (control) |
| Native reference | `/Users/aa/Desktop/MKLoRaApp/Modules/MKLoRaWAN-PIR` |

## Design instructions

The BLE layer mirrors the native SDK and lives in `src/sdk/`:

- `PIRCentralManager` — global manager: Bluetooth state, scanning, connection, the serial task queue and notification callbacks.
- `PIRInterface` — read commands and data parsing after the device is connected.
- `PIRInterfaceConfig` — configuration (write) commands.
- `PIRTaskAdopter` — frame parsing and task-ID mapping.
- `PIRSDKDefines` — protocol constants and enums.
- `PIRConnectModel` — connection/session state.

## Scanning Stage

In this stage `PIRCentralManager` scans and parses the advertisement data of LW007-PIR devices.

```ts
import PIRCentralManager from './src/sdk/PIRCentralManager';

const manager = PIRCentralManager.shared();
manager.delegate = {
  mk_pir_receiveDevice: device => {
    console.log(device.deviceName, device.macAddress, device.rssi, device.voltage);
  },
};
await manager.startScan();
// Stop when the device list is ready.
manager.stopScan();
```

## Connection Stage

The advertisement data includes whether the device requires a password (`needPassword`). Pass an 8-character password when required; otherwise connect without a password.

```ts
await manager.connectPeripheral(device.id);              // no password
await manager.connectPeripheral(device.id, '12345678');  // password required
```

```ts
await manager.disconnect();
```

# Get Started

### Development environment

- Node.js >= 22 and npm.
- iOS: Xcode + CocoaPods; run `cd ios && pod install` before building.
- Android: Android Studio (SDK 36), JDK 17+ and USB debugging enabled on the phone.

### Install and run

```bash
cd /Users/aa/Desktop/RN/LoRa/MKLoRaWANPIR
npm install
npm start
```

In another terminal:

```bash
npm run ios      # iOS
# or
npm run android  # Android
```

On Android, if Metro cannot connect, run `npm run android:reverse` and build again. Grant Bluetooth and location / nearby-devices permissions on first launch.

## Start Developing

### Get the shared instance of the manager

```ts
const manager = PIRCentralManager.shared();
```

### 1. Scan for devices

```ts
manager.delegate = {
  mk_pir_receiveDevice: device => {
    // device: ScannedDeviceModel
  },
};
await manager.startScan();
manager.stopScan();
```

### 2. Connect to a device

```ts
try {
  const device = await manager.connectPeripheral(deviceId, password);
  // connected
} catch (error) {
  // connection failed
}
```

### 3. Monitor the connection state

```ts
const status = manager.connectStatus;        // CentralConnectStatus
const bluetooth = manager.centralStatus();   // CentralManagerStatus
```

```ts
manager.setTabBarDisconnectListener({
  onDisconnectType: type => {
    // mk_pir_deviceDisconnectTypeNotification
  },
  onConnectStateChanged: () => {
    // mk_pir_peripheralConnectStateChangedNotification
  },
  onCentralStateChanged: () => {
    // mk_pir_centralManagerStateChangedNotification
  },
});
```

The raw notification names are exported as well:

```ts
import {NOTIFICATIONS} from './src/sdk/PIRCentralManager';
// NOTIFICATIONS.connectStateChanged / centralStateChanged / deviceDisconnectType
```

### 4. Read and configure the device

After the device is connected, use the helpers in `PIRInterface` (reads) and `PIRInterfaceConfig` (configuration). They are thin wrappers around the manager's serial task queue:

```ts
manager.addTaskWithTaskID(
  operationID,
  commandHex,
  response => {
    // response.result contains the parsed data
  },
  error => {
    // handle the error
  },
);
```

Read and config helpers follow the native block pattern: `helper(sucBlock, failedBlock)`.

### 5. Monitor device logs

```ts
manager.logDelegate = {
  mk_pir_receiveLog: log => {
    console.log(log);
  },
};
manager.notifyLogData(true);
```

## SDK code generation

Regenerate the TypeScript protocol layer from the native SDK after updating the native module:

```bash
python3 scripts/generate_operation_id.py
python3 scripts/generate_interface.py
python3 scripts/generate_interface_config.py
python3 scripts/generate_task_adopter.py
```

## Project notes

- LW007-PIR is a PIR / door / temperature-humidity sensor and is different from LW005-MP.
- BLE layout: `AA05` configuration and `AA06` control; `AA02` / `AA03` / `AA04` carry real-time PIR / door / temperature-humidity data.
- PIR-specific pages: PIR, Hall and T&H settings, EU868 single channel, battery period, self-test v2 and debug log on `AA07`.
- Tabs: LORA / GENERAL / BLUETOOTH / DEVICE.
- `scripts/setup_pir_project.py` bootstraps the project from the MP template.

# Change log

* 20261210 Rewrite the README in English;
