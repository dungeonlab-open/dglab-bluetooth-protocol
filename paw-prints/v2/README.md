# Pawprint Wireless Button Sensor 2.0

[简体中文](README_CN.md) | [Pawprint protocol versions](../README.md) | [Pawprint 1.1](../v1.1/README.md)

## Bluetooth Characteristics

| Service UUID | Characteristic UUID | Properties | Name | Size | Description |
|---|---|---|---|---|---|
| 0x180C | 0x150A | Write | WRITE | Up to 20 bytes | Write Bluetooth commands |
| 0x180C | 0x150B | Notify | NOTIFY | Up to 20 bytes | Receive Bluetooth response messages |

> Base UUID: `0000xxxx-0000-1000-8000-00805f9b34fb`. Replace `xxxx` with the service or characteristic UUID.

## Bluetooth Name

Pawprint Wireless Button Sensor V2.0: `47L120500`.

## Bluetooth Commands

Write all Pawprint commands to characteristic `0x150A` in service `0x180C`. Multibyte fields use big-endian order (high byte first). For example, 300 is encoded as `01 2C`.

### 50 Command

The 50 command sets the main indicator color and trigger mode.

> Send a 50 command within 5 seconds after connecting, or Pawprint will disconnect. Use the no-trigger mode until a trigger mode has been selected.

A `0x50` setting is 17 bytes:

```text
50 + indicator color (1 byte) + trigger mode (1 byte) + trigger settings (14 bytes)
```

Indicator colors `01–06` are yellow, red, purple, blue, cyan, and green. On receiving a 50 command, Pawprint clears the current trigger states and parameters, then evaluates the conditions in the new configuration.

#### Trigger Mode Configuration Layout

A trigger configuration occupies 15 bytes: a 1-byte mode and 14 bytes of settings. The available modes are:

| Trigger mode | Description |
|---|---|
| `0x00` | No trigger |
| `0x03` | Random reaction trigger |
| `0x04` | Probability trigger |
| `0x0F` | External voltage detection trigger |
| `0x05` | Button only, acceleration/angle only, or button + acceleration/angle |
| `0x11` | Light + button |
| `0x12` | Light + acceleration/angle |

#### No-Trigger Mode

Set the trigger mode and all 14 settings bytes to `00`. For example, set a yellow indicator with no trigger:

```TypeScript
HEX = `5001000000000000000000000000000000`
```

#### Accessory Interaction Trigger Modes

Use `0x05` for button only, acceleration/angle only, or button + acceleration/angle. Use `0x11` for light + button and `0x12` for light + acceleration/angle.

For light only, use either `0x11` or `0x12`, set the other trigger's event ID to `0`, and fill its remaining settings with `00`. Random reaction, probability, and external voltage each occupy a mode independently and cannot be combined with other triggers.

Event IDs are `1–24`; an ID of `0` disables a trigger in a combined setting. Parameters range from `0–255`; see [Parameter](#parameter). The complete `50` examples below use the yellow indicator `01`.

##### Random Reaction Trigger (0x03)

The shoulder lights turn green after a random delay within the configured range. Pressing the button within the reaction time turns off the lights and starts the next wait. Otherwise, the configured event is triggered and the lights blink red. Pressing the button while the event is active clears it and starts the next wait.

**Trigger settings**

```text
03 + event ID (1) + minimum random delay (2) + maximum random delay (2) + reaction time (2)
   + parameter increase time while active (1) + parameter decrease on deactivation (1)
   + parameter decrease time after deactivation (1) + parameter increase on activation (1) + 00 00 00
```

| Field | Size | Range | Description |
|---|---|---|---|
| Trigger event ID | 1 byte | 1–24 | Event reported if the reaction time expires without a press |
| Random delay range | 4 bytes | Each 1–65535 | Two big-endian integers for the lower and upper delay bounds, in seconds |
| Reaction time | 2 bytes | 1–65535 | Time in seconds to respond after the light turns green |
| Parameter increase time while active | 1 byte | 0–120 | Time for the parameter to increase from 0 to 255 |
| Parameter decrease on deactivation | 1 byte | 0–255 | Amount immediately subtracted on deactivation |
| Parameter decrease time after deactivation | 1 byte | 0–120 | Time for the parameter to decrease from 255 to 0 |
| Parameter increase on activation | 1 byte | 0–255 | Amount immediately added on activation |

See [Parameter Change Time](#parameter-change-time) for the two parameter time fields.

```TypeScript
// Event 7; random delay 30–50 seconds; reaction time 10 seconds.
// Parameter: +20 on activation, 20-second continuous increase;
// -50 on deactivation, followed by a 20-second continuous decrease.
HEX = `50010307001E0032000A14321414000000`
```

##### Probability Trigger (0x04)

A button press can trigger an event according to the configured probabilities. A triggered event lasts 1 second and then ends automatically, followed by the configured cooldown.

**Trigger settings**

```text
04 + (event ID, probability) × 6 + cooldown (2)
```

| Field | Size | Range | Description |
|---|---|---|---|
| Trigger event ID | 1 byte each | 1–24 | Up to six distinct event IDs; fill unused slots with `00 00` |
| Trigger probability | 1 byte each | 0–200 | Represents `0%–100%` in increments of `0.5%`. If the sum exceeds 200, the device discards the excess starting with the last slot |
| Cooldown | 2 bytes | 0–65535 | Seconds; presses cannot trigger another event during cooldown |

The behavior of unassigned probability and of a single enabled event remains to be confirmed.

```TypeScript
// Event 5: 30%; event 2: 40%; cooldown: 600 seconds.
HEX = `500104053C025000000000000000000258`
```

##### External Voltage Detection Trigger (0x0F)

**Trigger settings**

```text
0F + event ID (1) + internal pull-up setting (1) + lower voltage bound (1)
   + upper voltage bound (1) + parameter mapping range (1) + 9 bytes of 00
```

| Field | Size | Range | Description |
|---|---|---|---|
| Trigger event ID | 1 byte | 1–24 | Event reported when voltage is outside the target range |
| Internal pull-up setting | 1 byte | 0–1 | `00`: high level; `01`: high impedance |
| Target voltage range | 2 bytes | Each 0–255 | Lower and upper bounds, in that order; the lower bound must be smaller |
| Parameter mapping range | 1 byte | 0–255 | The voltage difference from a threshold at which the parameter reaches its maximum; `0` disables parameter mapping |

The lower bound, upper bound, and mapping range use the same conversion to volts:

```text
value <= 232: round(value / 8) × 0.07
value > 232: 2.10
```

For these nonnegative values, `round` rounds halves up; keep two decimal places. For example, `0x38` (56) corresponds to `0.49 V` and `0xA8` (168) to `1.47 V`.

For example, with target range `0.49–1.47 V` and mapping range `0.49 V`, the parameter is 0 at the upper bound of `1.47 V`. Above it, the parameter increases linearly with the difference and reaches 255 at `1.96 V`. The same applies below the lower bound: the parameter reaches 255 at `0 V`.

```TypeScript
// Event 7; high level; target range 1.33–1.82 V; mapping range 0.77 V.
HEX = `50010F070098D058000000000000000000`
```

The 2.0 voltage input pin, wiring, and hardware voltage limit still need confirmation. The hardware instructions in the [external voltage guide](../extvoltageinput/README.md) apply to 1.1 and should not be applied to 2.0 until its hardware has been confirmed.

##### Button Settings: Shared by 0x05 and 0x11

Button settings occupy 6 bytes. Modes `05` and `11` use the same first 6 bytes:

| Offset | Contents |
|---|---|
| 0 | Button setting: event ID, detection method, and force level or position |
| 1 | Bit 0: `0` trigger on press, `1` trigger on release; higher bits are used by acceleration/angle in `05` and set to 0 in `11` |
| 2 | Parameter increase time while active |
| 3 | Parameter decrease on deactivation |
| 4 | Parameter decrease time after deactivation |
| 5 | Parameter increase on activation |

The button setting at offset 0 contains:

| Bits | Meaning |
|---|---|
| 0–4 | Button event ID; `0` disables the button trigger |
| 5 | Detection method: `0` force, `1` position |
| 6–7 | Force level or position; `11` is undefined |

| Bits 6–7 | Force: trigger on press | Force: trigger on release | Position |
|---|---|---|---|
| `00` | Slight press | Full release | Top |
| `01` | Medium press | Medium release | Right |
| `10` | Full press | Slight release | Left |

The force-level order reverses for release triggers. Calculate the button setting byte as:

```text
button setting = event ID | (detection method << 5) | (force level or position << 6)
```

For example, event ID 3 and the left position give `03 | 20 | 80 = A3`.

##### Acceleration/Angle Settings: Shared by 0x05 and 0x12

Acceleration and angle are mutually exclusive submodes. Event ID `0` disables this trigger. Interpret the 6-byte threshold area according to the submode:

| Submode | 6-byte threshold area |
|---|---|
| Acceleration `0` | Detection mode (1 byte: `00` below, `01` above) + threshold (2 bytes, `0–400`) + `00 00 00` |
| Angle `1` | X lower, X upper, Y lower, Y upper, Z lower, Z upper; each a 1-byte signed integer |

Angle protocol values range from `-127–127`; ordinary thresholds are `-126–126`, and the corresponding angle values are twice the protocol values. Lower bound `-127` disables detection on that side; upper bound `127` disables detection on that side. An axis is not checked when its bounds are set to `[-127, 127]`. `-128` (`80`) is not used in 2.0.

Activation debounce settings `0–7` use steps of `0.1` seconds; `0` disables debounce. The actual activation delay remains to be confirmed against firmware. A deactivation debounce of `0` disables debounce; for `1–7`, the time is `value × 0.1 + 0.05` seconds. For example, `5` means `0.55` seconds.

The parameter mapping range is `0–255`; `0` disables parameter mapping. For example, if acceleration above 100 triggers and the mapping range is 20, a reading of 100 corresponds to parameter 0, a reading of 120 corresponds to parameter 255, and values in between map linearly. In angle mode, the greatest difference beyond the threshold among the three axes is divided by 2 for parameter mapping.

##### Button + Acceleration/Angle Trigger (0x05)

The button and acceleration/angle conditions can be enabled individually or together. Set the event ID of an unused condition to `0`.

**Trigger settings**

| Offset | Length | Contents |
|---|---:|---|
| 0–5 | 6 | Button settings; see [Button Settings](#button-settings-shared-by-0x05-and-0x11) |
| 6 | 1 | Acceleration/angle event ID |
| 7–12 | 6 | Acceleration/angle threshold area |
| 13 | 1 | Acceleration/angle parameter mapping range |

Offset 1 of the button settings also contains acceleration/angle settings:

```text
bit 0     Button: 0 press / 1 release
bit 1     Acceleration / angle: 0 acceleration / 1 angle
bits 2–4  Activation debounce
bits 5–7  Deactivation debounce
```

```TypeScript
// Button only: event 3, left-side release; parameter increase time 10 seconds,
// -20 on deactivation, 30-second decrease time, +40 on activation.
HEX = `500105A3010A141E280000000000000000`

// Button + acceleration: button event 3, slight press; acceleration event 3,
// trigger above 300. Acceleration activation debounce setting 3,
// deactivation debounce 0.55 seconds, mapping range 9.
HEX = `50010503AC000000000301012C00000009`

// Angle only: event 4, protocol thresholds X [-1, 2], Y [-3, 4], Z [-5, 6];
// activation debounce setting 3, deactivation debounce 0.55 seconds, mapping range 9.
HEX = `50010500AE0000000004FF02FD04FB0609`
```

##### Light Settings: Shared by 0x11 and 0x12

Light settings occupy 5 bytes: event ID, mode and debounce setting, lower threshold, upper threshold, and parameter mapping range, each 1 byte. Light readings represent relative intensity; a larger value indicates stronger light.

Mode and debounce setting:

| Bits | Meaning |
|---|---|
| 0–1 | `00` trigger below the lower bound; `01` above the upper bound; `11` outside the range; `10` reserved |
| 2–4 | Activation debounce, `0–7` represents `0–0.7` seconds |
| 5–7 | Deactivation debounce, `0–7` represents `0–0.7` seconds |

Unlike acceleration/angle debounce, light deactivation debounce does not add `0.05` seconds.

Write the lower and upper thresholds as protocol values `0–255`. Convert them to reference light intensity as follows:

```text
0–127: protocol value × 2
128–255: protocol value × 10
```

For example, threshold values `7E` (126) and `82` (130) correspond to reference light intensities 252 and 1300. No threshold encoding represents a light intensity between 254 and 1280.

The parameter mapping range is a separate `0–255` value: the parameter increases linearly with the light difference beyond the trigger threshold and reaches 255 when that difference equals the mapping range. A mapping range of `0` disables parameter mapping.

##### Light + Button Trigger (0x11)

For light only, set the button event ID to `0` and fill button settings at offsets `0–5` with `00`.

**Trigger settings**

| Offset | Length | Contents |
|---|---:|---|
| 0–5 | 6 | Button settings; fill with 0 when the button is disabled |
| 6–10 | 5 | Light settings |
| 11–13 | 3 | Reserved, fill with `00` |

```TypeScript
// Light only: event 3, trigger above protocol threshold range [126, 130], mapping range 9,
// activation debounce 0.2 seconds, deactivation debounce 0.5 seconds.
HEX = `50011100000000000003A97E8209000000`

// Button event 3: left-side release, same parameter settings as the button example above.
// Light event 3: trigger above the range, protocol thresholds [126, 130], mapping range 9,
// activation debounce 0.2 seconds, deactivation debounce 0.5 seconds.
// A9 = (5 << 5) | (2 << 2) | 1.
HEX = `500111A3010A141E2803A97E8209000000`
```

##### Light + Acceleration/Angle Trigger (0x12)

For light only, set the acceleration/angle event ID to `0` and fill acceleration/angle settings at offsets `5–13` with `00`.

**Trigger settings**

| Offset | Length | Contents |
|---|---:|---|
| 0–4 | 5 | Light settings |
| 5 | 1 | Acceleration/angle submode and debounce setting |
| 6 | 1 | Acceleration/angle event ID; `0` disables this trigger |
| 7–12 | 6 | Acceleration/angle threshold area |
| 13 | 1 | Acceleration/angle parameter mapping range |

At offset 5, bit 0 is the submode, bits 1–3 are activation debounce, bits 4–6 are deactivation debounce, and bit 7 is reserved and set to 0.

```TypeScript
// Light event 3: trigger outside protocol threshold range [127, 128], mapping range 9,
// activation debounce 0.2 seconds, deactivation debounce 0.5 seconds.
// AB = (5 << 5) | (2 << 2) | 3.
// Acceleration event 3: trigger above 300, mapping range 7,
// activation debounce setting 3, deactivation debounce 0.55 seconds.
// 56 = (5 << 4) | (3 << 1) | 0.
HEX = `50011203AB7F8009560301012C00000007`

// Light event 3: trigger below protocol threshold range [1, 5]; debounce and mapping values are 0.
// Angle event 4: protocol thresholds X [-1, 2], Y [-3, 4], Z [-5, 6],
// mapping range 9, activation debounce setting 3, deactivation debounce 0.55 seconds.
HEX = `50011203000105005704FF02FD04FB0609`
```

##### Parameter Change Time

Increase and decrease times for button and random-reaction triggers each occupy 1 byte. `0` or a value above `120` disables continuous change; `1–60` represent 1–60 seconds; `61–120` represent 1–60 minutes. The value specifies the time to change the parameter from 0 to 255 or from 255 to 0. For example, `20` means 20 seconds, at a rate of `255 / 20 = 12.75` per second.

### 5F Command

The 5F command resets the parameters for all events in the current trigger mode to 0 and cancels any active triggers. The trigger configuration remains in effect. The device reports a parameter value of 0 in a 5C message for each configured event.

```text
0x5F (1-byte command header) + 00 (1-byte padding)
```

```TypeScript
// Reset the parameters in the current trigger mode
HEX = `5F00`
```

### 60 Command

The 60 command starts automatic detection of the current range of movement along Pawprint's X, Y, and Z axes.

```text
0x60 (1-byte command header) + 00 (1-byte padding)
```

```TypeScript
// Start automatic angle range detection
HEX = `6000`
```

> 1. After receiving the command, Pawprint stops active triggers and clears intermediate values. The shoulder lights stay green for 3 seconds during preparation, then yellow for 10 seconds while data is collected.
> 2. The shoulder lights turn off when detection completes, and an [F1 message](#f1-message) reports the XYZ ranges. Send another 50 command to resume trigger detection.
> 3. Sending a new 50 command during detection stops it and applies the new configuration. Sending another 60 command discards the collected data and restarts detection.

### 70 Command

The 70 command lights Pawprint's shoulder lights or sets them to blink. See [Indicator and Shoulder-Light Colors](#indicator-and-shoulder-light-colors) for the color values.

```text
// Set a steady shoulder-light color
0x70 (1-byte command header) + xx (1-byte color)
// Set blinking shoulder-light colors
0x70 (1-byte command header) + xx (1-byte color 1) + xx (1-byte color 2) + xx (1-byte blink mode)
```

Blink modes: `01` slow, `02` fast, `03` stop.

```TypeScript
// Show yellow
HEX = `7001`
// Blink slowly between red and blue
HEX = `70020401`
```

### 80 Command

The 80 command starts automatic detection of the range of light intensity measured by the light sensor.

```text
0x80 (1-byte command header) + 00 (1-byte padding)
```

```TypeScript
// Start automatic light range detection
HEX = `8000`
```

> 1. After receiving the command, Pawprint stops active triggers and clears intermediate values. The shoulder lights stay blue for 3 seconds during preparation, then red for 10 seconds while data is collected.
> 2. The shoulder lights turn off when detection completes, and an [F1 message](#f1-message) reports the minimum and maximum light intensities. Send another 50 command to resume trigger detection.

## Bluetooth Response Messages

Pawprint returns messages through the Notify characteristic `0x150B` in service `0x180C`. Enable notifications after connecting.

### 51 Message

Pawprint reports its status when it receives a 50 or 60 command and when the battery or another status changes.

```text
0x51 (1-byte message header) + xx (1-byte indicator color) + 0x05 (1-byte device type) + xx (1-byte battery percentage)
```

The battery percentage is `0–100`; `0xF0–0xFE` are reserved as battery error codes.

```TypeScript
// Yellow indicator, Pawprint 2.0, battery 100%
HEX = `51010564`
```

### 5A Message

Pawprint immediately reports a 5A message when an event is triggered.

```text
0x5A (1-byte message header) + xx (1-byte indicator color) + xx (1-byte event ID) + xx (1-byte parameter)
```

```TypeScript
// Yellow indicator, event ID 7, parameter 100
HEX = `5A010764`
```

### 5C Message

Pawprint reports a 5C message when the parameter value for a trigger event changes.

```text
0x5C (1-byte message header) + xx (1-byte indicator color) + xx (1-byte event ID) + xx (1-byte parameter)
```

```TypeScript
// Yellow indicator, event ID 7, parameter updated to 128
HEX = `5C010780`
```

### F1 Message

After automatic detection, Pawprint reports its result in an F1 message. The second byte distinguishes angle and light detection.

#### Angle Detection Result (0x61)

```text
0xF1 (1-byte message header) + 0x61 (1-byte fixed value) +
xxxxxxxx (4-byte X-axis range: 2-byte lower bound + 2-byte upper bound) +
xxxxxxxx (4-byte Y-axis range: 2-byte lower bound + 2-byte upper bound) +
xxxxxxxx (4-byte Z-axis range: 2-byte lower bound + 2-byte upper bound)
```

Each bound is a signed 2-byte two's-complement integer in big-endian order. To use a value as a 0x05 / 0x12 angle threshold, divide it by 2, truncate toward zero, and clamp it to `-127–127`.

```TypeScript
// Detected ranges: X [-20, 40], Y [-60, 60], Z [-127, 10]
HEX = `F161FFEC0028FFC4003CFF81000A`
// Converted 0x05 / 0x12 angle protocol values: X [-10, 20], Y [-30, 30], Z [-63, 5]
```

#### Light Detection Result (0x81)

```text
0xF1 (1-byte message header) + 0x81 (1-byte fixed value) +
xxxxxxxx (4-byte minimum light intensity) + xxxxxxxx (4-byte maximum light intensity)
```

The minimum and maximum are 4-byte IEEE 754 floating-point numbers in big-endian order. They represent the reference light intensity measured by the sensor.

```TypeScript
// Detected light range: 1.5–50.0
HEX = `F1813FC0000042480000`
```

## Other Notes

### Parameter

Each event can carry a parameter from `0–255` in addition to its trigger state, representing the degree of activation. Button and random-reaction modes can configure parameter changes on activation and deactivation. Acceleration, angle, light, and external voltage modes can configure a parameter mapping range.

Multiple conditions in the same mode can share an event ID. Any matching condition activates the event, and it clears only when none of the conditions match. Each condition calculates its parameter independently, and the largest value is reported.

### Indicator and Shoulder-Light Colors

Main indicator colors range from `0x01–0x06`; shoulder-light colors range from `0x00–0x07`.

| Value | 0x00 | 0x01 | 0x02 | 0x03 | 0x04 | 0x05 | 0x06 | 0x07 |
|---|---|---|---|---|---|---|---|---|
| Color | Off | Yellow | Red | Purple | Blue | Cyan | Green | White |
