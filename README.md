# LC-Tech-esphome
LC-Tech 4CH Relay ESPHome - DATENZWERG HEAT CONTROL

## Hardware reference (13 December 2026)
ESP8266EX, Tasmota 14.2.0, LC-Tech_4CH template. Baudrate 115200, 8N1, SerialLog 0. Original ESP-01 UART TX GPIO1, RX GPIO3. Rule1 enabled; Rule2 and Rule3 empty. Template: `{"NAME":"LC-Tech_4CH ","GPIO":[288,1,32,1,0,0,0,0,224,225,226,227,0,0],"FLAG":0,"BASE":18}`.

| Relay | ON (hex) | OFF (hex) | Planned function |
|---|---|---|---|
| 1 | A00101A2 | A00100A1 | Pump 1 |
| 2 | A00201A3 | A00200A2 | Pump 2 |
| 3 | A00301A4 | A00300A3 | Additional oil burner inhibit |
| 4 | A00401A5 | A00400A4 | Boiler room light |

Tasmota `SerialSend5 A00101A2` and `SerialSend5 A00100A1` physically tested successfully. All four commands observed in Rule1 logs; physical operation of channels 2–4 still to be independently verified. At boot the controller sends AT+CWMODE=2, AT+RST, AT+CIPMUX=1, AT+CIPSERVER=1,8080, AT+CIPSTO=360. No AT-response rule configured in working Tasmota; start ESPHome testing without an AT handshake. No evidence that a handshake is required for this board.

## Planned controller
ESP32-WROOM-32 DevKit replacing ESP-01. Proposed GPIO assignments: UART TX17/RX16, DS18B20 bus GPIO23 (4.7k pull-up to 3.3V), LCD1602 I2C SDA21/SCL22, up25/OK26/down27, potential-free light switch32. Four sensors: flow, return, boiler, buffer tank. Verify board UART voltage and socket pinout before connection; use appropriate I2C level shifting for 5V LCD. Proposed 12V-to-5V converter, subject to supply verification.

Local menu: adjustable pump on/off temperatures and hysteresis, oil inhibit/release thresholds, sensor assignment, auto/manual modes, persisted settings, Home Assistant synchronization. Light switch changes relay state on either edge, ignoring initial state at boot. Optional fault blinking must preserve normal lighting and restore requested state, with local fault display and acknowledgement. Local autonomous control, native ESPHome API and OTA.

## Safety and status
Bench testing only, no connected pumps or burner for relay-test.yaml. Independent emergency stop, thermal protection and safety limiters remain in place. R3 is an additional operating inhibit, not a safety-rated emergency stop. Define safe failure behavior for each pump and burner, verify relay inductive/inrush ratings, provide appropriate isolation/enclosure and qualified mains installation. Do not rely on the light as a safety alarm. ESPHome test firmware is not compiled or hardware-tested yet. No final heating thresholds or pump logic agreed.
