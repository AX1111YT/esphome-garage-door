# Standalone ESP32 Garage Door Controller (ESPHome)

A simple, garage door controller for the ESP32, built on ESPHome. No Home Assistant, No anything execpt the ESP32 web-dashbaord.

## Features

- Three relays for Open, Close, and Stop, wired the same way as the physical wall buttons
- Relays pulse for 400ms then switch off on their own, same as tapping a physical button
- A magnetic reed switch reports whether the door is actually open or closed
- Dashboard's reachable at the esp32 ip
- Relays default to OFF on boot or power loss, so a reset or outage won't accidentally trigger the door

## Hardware

- ESP32 dev board
- 3-channel relay module (or three individual relays), wired into your garage door opener's dry contacts
- 1 magnetic reed switch for closed-state detection

## Pinout (change these xD)

| Component | GPIO Pin | Description |
|---|---|---|
| Open Relay | `GPIO 69` | Opens the door |
| Close Relay | `GPIO 69` | Closes the door |
| Stop Relay | `GPIO 69` | Stops the door mid-travel |
| Reed Switch | `GPIO 69` | Grounds out when the door is closed |

Heads up: some relay boards are active-high, so you might need to invert the logic in the YAML script if yours triggers on HIGH instead of LOW.
