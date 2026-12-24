# ESP32 IR blaster for a BAFX IR extender (den-ir)

An ESPHome ESP32 (`den-ir`) wired straight into the receiver jack of a BAFX IR
extender in an AV cabinet, so Home Assistant can drive the living-room gear
through the extender's emitters. Includes the full captured Xfinity XR15
(IR/XMP) button set as Home Assistant buttons.

Built by Tristan with Dave. Companion write-up: Bench and Code,
"ESP32 IR Blaster Through a BAFX IR Extender for Home Assistant".

## Files

| File | Purpose |
|---|---|
| `den-ir.yaml` | The working ESPHome config: IR receiver for learning, IR transmitter into the BAFX jack, 32 X1 buttons. |
| `secrets.yaml.example` | Template for your `secrets.yaml`. |

## Hardware

- ESP32 dev board (`esp32dev`)
- IR receiver module on GPIO14 (used for capturing codes)
- 1N4148 diode
- 3.5 mm plug/cable to the BAFX extender's IR receiver port
- BAFX IR extender with its emitters placed at the equipment
- Dual USB charger (both devices powered from it, which gives them a shared ground)

## Wiring into the BAFX jack

Dave measured the BAFX eye/receiver port on October 24, 2026:

| BAFX jack wire | Measured as | Connection |
|---|---|---|
| Red | +5 V | Leave unconnected |
| Green | Ground | ESP32 GND (shared ground) |
| White (tip) | Signal, idles at 0 V (active high) | 1N4148 diode from GPIO32, stripe toward the tip |

- **GPIO32** goes to the diode's anode side; the diode's striped (cathode) end goes to the **white** signal line (tip).
- **The diode matters.** Without it, the ESP32's push-pull output holds the shared line low while idle and stops the BAFX IR eye on that line from working.
- **Shared ground matters.** In an early test with the ground left off, a signal got through but came out garbled (it triggered the wrong command on the Yamaha receiver).

Transmitter settings that work:

```yaml
remote_transmitter:
  pin:
    number: GPIO32
    inverted: false
  carrier_duty_percent: 33%
```

The BAFX input wants a carrier-modulated, active-high signal that idles low.
Earlier attempts assumed a demodulated, idle-high signal (`inverted: true`,
100% duty), which is why the first jack configs did not work.

## Setup

1. Copy `den-ir.yaml` into your ESPHome config folder.
2. Copy `secrets.yaml.example` to `secrets.yaml` and fill in your own values.
3. Flash with `esphome run den-ir.yaml`, then adopt the device in Home Assistant.

## Capturing your own codes

The receiver on GPIO14 logs everything it sees (`dump: all`). Press a button on
your remote, copy the `Received Pronto` data from the log, and paste it into a
`remote_transmitter.transmit_pronto` action.

The Xfinity XR15 in IR mode sends **two frames per press**, so each button in
`den-ir.yaml` sends frame 1, waits (100 to 200 ms, matching the captured gap),
then sends frame 2. Each Pronto string starts with `0000 006D`, which is a
carrier of about 38 kHz.

Buttons included: Rewind, Play/Pause, Fast Forward, Exit, Record, Page Up,
Guide, Xfinity, Page Down, A, Up, B, Left, OK, Right, C, Down, D, Back, Info,
1 to 9, 0, Channel Up, Channel Down. No Power key was captured; the Xfinity
key wakes the X1 from standby.

## Home Assistant example

```yaml
# Press digits 5 then OK to jump to channel 5
den_nbc:
  alias: Den NBC
  sequence:
    - action: button.press
      target: { entity_id: button.den_ir_x1_5 }
    - delay: { milliseconds: 400 }
    - action: button.press
      target: { entity_id: button.den_ir_x1_ok }
```

Entity IDs depend on your device and area names, so check them in
Settings > Devices & services > Entities.

## Disclaimer

Unofficial, not affiliated with BAFX, Comcast/Xfinity or ESPHome. Use at your own risk.

## License

MIT. See [LICENSE](LICENSE).
