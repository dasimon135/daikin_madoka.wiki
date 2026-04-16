The Daikin Madoka BRC1H are wall-mounted thermostats controllable only via the Daikin mobile app over Bluetooth. No Wi-Fi, no usable official cloud. This integration lets you control them directly from Home Assistant.

**Two approaches:**
- **HA custom integration** — direct Bluetooth connection from the HA server
- **ESPHome component** — an ESP32 acts as a Bluetooth proxy (flexible placement)

## Features

- Full control: **mode** (heat, cool, auto, fan only, dry), **target temperature**, **fan speed**
- **Ambient temperature** sensor
- Fan modes: Auto, Low, Mid, High
- Temperature range: 16°C – 32°C
- Automatic reconnection on BLE disconnect
- Compatible with **ESP32** and **ESP32-S3** (M5Stack Atom Lite / Atom S3 Lite)

---

## Option 1: HA Custom Integration (direct Bluetooth)

### Requirements

- Home Assistant with Bluetooth access (USB BLE adapter if needed)
- If HA runs in Docker: DBUS access required (see below)
- Thermostat must be within Bluetooth range of the HA server (~10 m)

> :warning: **Note (March 2026):** the `pymadoka` library uses `from bleak import discover`, a function removed since bleak 0.20. Recent HA versions ship an incompatible bleak version. If you hit `cannot import name 'discover' from 'bleak'`, switch to **Option 2 (ESPHome)** — it works without dependency issues.

### Installation

1. Download the folder from the [GitHub repo](https://github.com/dasimon135/daikin_madoka/tree/main)
2. Copy it to `custom_components/daikin_madoka/` in your HA config directory
3. Restart Home Assistant

Via the HA terminal (SSH) in one line:

```
cd /config/custom_components && mkdir -p daikin_madoka && cd daikin_madoka && wget -q https://github.com/dasimon135/daikin_madoka/archive/main.zip && unzip -q main.zip && cp daikin_madoka-main/{__init__,climate,config_flow,const,sensor}.py daikin_madoka-main/{manifest,strings}.json . && cp -r daikin_madoka-main/translations . && rm -rf daikin_madoka-main main.zip
```

### Bluetooth pairing (required)

```
bluetoothctl
agent KeyboardDisplay
remove <BRC1H_MAC_ADDRESS>
scan on
scan off
pair <BRC1H_MAC_ADDRESS>
```

> :warning: Confirm on the thermostat quickly after `pair` — the pairing request expires after a few seconds.

### Configuration in HA

Go to **Settings → Integrations → Add → Daikin Madoka** and fill in:
- Bluetooth MAC address of the BRC1H
- Bluetooth adapter name (usually `hci0`)

Two entities are created:
- **Climate**: full control (mode, temperature, fan)
- **Sensor**: ambient temperature

### Docker / VM: DBUS configuration

If HA runs in Docker, add to `docker-compose.yml`:

```yaml
volumes:
  - /var/run/dbus/system_bus_socket:/var/run/dbus/system_bus_socket
privileged: true
```

---

## Option 2: ESP32 proxy via ESPHome (recommended)

This is the approach used daily in this project. An **M5Stack Atom Lite** (or any ESP32) placed near the thermostat acts as a Bluetooth proxy.

### Advantages
- HA server doesn't need to be within Bluetooth range
- Works perfectly in Docker/VM without DBUS
- A single ESP32 can handle **multiple thermostats**
- Excellent reliability with automatic reconnection

### Tested hardware

Platform | Chip | Status
--- | --- | ---
M5Stack Atom Lite | ESP32 | :white_check_mark:
M5Stack Atom S3 Lite | ESP32-S3 | :white_check_mark:
Generic ESP32 DevKit | ESP32 | :white_check_mark:

### Component installation

```yaml
external_components:
  - source: github://dasimon135/daikin_madoka@main
    components: [ madoka, ble_client ]
```

> The bundled `ble_client` component is a patched version compatible with ESPHome 2025.10.0+, tested and validated on ESPHome 2026.4 (v2.1.1+).

### Full config (M5Stack Atom Lite)

```yaml
substitutions:
  name: madoka-proxy
  friendly_name: "Madoka BLE Proxy"

esphome:
  name: ${name}
  friendly_name: ${friendly_name}

esp32:
  board: m5stack-atom
  framework:
    type: esp-idf

wifi:
  ssid: !secret wifi_ssid
  password: !secret wifi_password

logger:

api:
  encryption:
    key: !secret api_key

ota:

external_components:
  - source: github://dasimon135/daikin_madoka@main
    components: [ madoka, ble_client ]

esp32_ble_tracker:
  id: ble_tracker      # required for the re-pairing switch (see below)
  max_connections: 2

bluetooth_proxy:
  active: false

ble_client:
  - mac_address: "F0:B3:1E:87:AF:FE"   # Your Madoka MAC
    id: madoka_living
    on_disconnect:
      then:
        - ble_client.connect: madoka_living

climate:
  - platform: madoka
    name: "Madoka Living Room"
    ble_client_id: madoka_living
    update_interval: 15s
```

### ESP32-S3 config (M5Stack Atom S3 Lite)

Replace or add the `esp32` block:

```yaml
esp32:
  board: m5stack-atoms3
  variant: esp32s3
  framework:
    type: esp-idf
    version: recommended
    sdkconfig_options:
      CONFIG_BT_BLE_50_FEATURES_SUPPORTED: y
      CONFIG_BT_BLE_42_FEATURES_SUPPORTED: y

# REQUIRED for Madoka pairing on ESP32-S3
esp32_ble:
  io_capability: display_yes_no
```

### Pairing process (ESP32)

1. Flash the config and open the ESPHome logs
2. A **6-digit code** appears in the logs — the same code is shown on the Madoka
3. **Confirm on the thermostat** (OK button)
4. Subsequent connections are automatic (bonding stored)

### Multiple thermostats

A single ESP32 can handle 2 thermostats simultaneously (`max_connections: 2`):

```yaml
ble_client:
  - mac_address: "F0:B3:1E:87:AF:FE"
    id: madoka_living
    on_disconnect:
      then:
        - ble_client.connect: madoka_living
  - mac_address: "1C:54:9E:90:E3:0E"
    id: madoka_bedroom
    on_disconnect:
      then:
        - ble_client.connect: madoka_bedroom

climate:
  - platform: madoka
    name: "Madoka Living Room"
    ble_client_id: madoka_living
    update_interval: 15s
  - platform: madoka
    name: "Madoka Bedroom"
    ble_client_id: madoka_bedroom
    update_interval: 15s
```

---

## Tip: reclaiming the thermostat for your phone (re-pairing)

> Thanks to @Quev1n for finding and sharing this solution! :clap:

**Problem**: when you delete pairings on the Madoka to reconnect with the phone app, the ESP32 keeps trying to reconnect and blocks the phone from pairing.

**Solution**: a switch in Home Assistant to temporarily stop the BLE scan.

Add these blocks to your YAML config (the `id: ble_tracker` on `esp32_ble_tracker` is required, as shown in the config above):

```yaml
switch:
  - platform: template
    name: "Madoka Proxy Active"
    id: proxy_enabled
    optimistic: true
    restore_mode: RESTORE_DEFAULT_ON
    turn_on_action:
      - script.execute: start_ble
    turn_off_action:
      - script.execute: stop_ble

script:
  - id: stop_ble
    then:
      - logger.log: "Stopping BLE"
      - lambda: |-
          id(ble_tracker).stop_scan();

  - id: start_ble
    then:
      - logger.log: "Starting BLE"
      - lambda: |-
          id(ble_tracker).start_scan();
```

**Procedure:**
1. In HA, turn the **"Madoka Proxy Active"** switch **OFF**
2. Pair your phone with the Madoka and make your changes
3. Turn the switch back **ON** — the ESP32 reconnects automatically

---

## Troubleshooting

Problem | Solution
--- | ---
`cannot import name 'discover' from 'bleak'` | bleak too recent — switch to the ESPHome option
"device not found" | Thermostat connected to another device — disconnect it first
"cannot connect" | DBUS not available (Docker) or no BT adapter found
Pairing fails (error 0x52) | On ESP32-S3: check `esp32_ble: io_capability: display_yes_no`
2nd thermostat won't connect | Normal — connections are sequential, wait for the 1st to pair
`AttributeError: consume_connection_slots` | Use the patched `ble_client` bundled in this repo
`register_action() is missing synchronous=` or `-Wdeprecated-declarations` warnings | Update to **v2.1.1** — all these warnings are resolved

---

## Credits

- Original HA integration: [@mduran80](https://github.com/mduran80) / pymadoka
- ESPHome madoka component: [Petapton/esphome](https://github.com/Petapton/esphome)
- ESPHome 2025.10+ compatibility fixes and ESP32-S3 support: this repo
- Re-pairing BLE switch tip: @Quev1n

---

**GitHub**: https://github.com/dasimon135/daikin_madoka (branch `main`)
