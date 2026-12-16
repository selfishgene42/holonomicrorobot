# Holonomic Robot

An Arduino **three-wheel omnidirectional robot** (holonomic "kiwi drive") steered with a **Wii Nunchuk** over Bluetooth. Push the stick and the robot slides that way without turning first. Hold **C** and tilt the Nunchuk to spin it.

By Rafdy Amestira with Rendy Devara · November 2018

## How it works

```text
 Wii Nunchuk
     │ I²C
     ▼
 Remote Arduino  (remote/nunchuck_read)
     │ Serial, 115200 baud
     ▼
 Bluetooth module  ~~~~ "$x,y,z" ~~~~►  Bluetooth module
                                            │ Serial3, 115200 baud
                                            ▼
                                        Arduino Mega 2560  (robot/holonomic_motor_v3)
                                            │ kiwi-drive kinematics → direction + PWM
                                            ▼
                                        3 × H-bridge ──► 3 × DC motor + omni wheel
```

1. The **remote** reads the Nunchuk over I²C. It scales the joystick to `x, y` in −500…500 and, only while **C** is held, the sideways tilt to `z` in −500…500. It sends these as `$x,y,z` lines out of its serial port into a Bluetooth module.
2. The **robot** receives the lines on `Serial3`, turns `(x, y, z)` into three wheel speeds and directions, and drives three DC motors through H-bridge drivers.
3. Over USB, the robot prints debug output and accepts keyboard test commands.

## Repository layout

```text
holonomicrorobot/
├── robot/
│   └── holonomic_motor_v3/       # robot firmware (Arduino Mega 2560)
├── remote/
│   └── nunchuck_read/            # Nunchuk remote: sends "$x,y,z" over serial/Bluetooth
└── experimental/
    └── nrf24/                    # unfinished nRF24L01 radio link, not used by the robot
        ├── nrf_nunchuk/          #   transmitter: Nunchuk → nRF24L01
        └── receiver_holonomic/   #   receiver test: prints the received x / y
```

Each sketch is in a folder named after it, as the Arduino IDE requires.

## Hardware

**Robot**

- Arduino **Mega 2560**. The firmware uses `Serial3` and pins 22–32, which only the Mega has.
- 3 × DC gear motor with omni wheels, mounted 120° apart.
- 3 × H-bridge driver with two direction inputs and one PWM input each. The motor code is adapted from the VNH2SP30 "Monster Moto Shield" example; any driver with this interface works.
- Serial Bluetooth module (e.g. HC-05 / HC-06).
- Motor battery, plus a supply for the Mega.

**Remote**

- Wii Nunchuk (use a breakout adapter, or cut the cable).
- Arduino Uno, Nano or similar (needs I²C and a hardware serial port).
- Serial Bluetooth module that can act as master (e.g. HC-05), paired with the robot's module.
- Battery.

## Wiring

### Robot (Arduino Mega 2560)

| Signal | Mega pin | In code |
|---|---|---|
| Motor 1 direction A / B | D22 / D24 | `MOTOR_A1_PIN` / `MOTOR_B1_PIN` |
| Motor 1 PWM | D2 | `PWM_MOTOR_1` |
| Motor 2 direction A / B | D28 / D26 | `MOTOR_A2_PIN` / `MOTOR_B2_PIN` |
| Motor 2 PWM | D3 | `PWM_MOTOR_2` |
| Motor 3 direction A / B | D32 / D30 | `MOTOR_A3_PIN` / `MOTOR_B3_PIN` |
| Motor 3 PWM | D4 | `PWM_MOTOR_3` |
| Bluetooth module TX | D15 (RX3) | `Serial3`, 115200 baud |
| Bluetooth module RX | D14 (TX3) | optional, the robot only listens |
| USB | — | `Serial`, 115200 baud: debug output and test menu |

`motorGo()` drives each H-bridge like this:

| Command | A | B |
|---|---|---|
| `CW` | LOW | HIGH |
| `CCW` | HIGH | LOW |
| `BRAKE` | LOW | LOW |

If a wheel turns the opposite way to what the [kinematics](#kinematics) expect, swap that motor's two wires.

### Remote (Arduino Uno / Nano)

| Signal | Pin |
|---|---|
| Nunchuk SDA (data) | A4 |
| Nunchuk SCL (clock) | A5 |
| Nunchuk power | 3.3 V and GND |
| Bluetooth module RX | D1 (TX) |

> **Notes**
> - The Bluetooth module shares D0/D1 with USB, so disconnect it while uploading.
> - HC-05/HC-06 RX pins use 3.3 V logic. Where a 5 V Arduino TX pin drives one, put a voltage divider in between (e.g. 1 kΩ / 2 kΩ).

## Software setup

1. Install the **Arduino IDE** (1.8.x or 2.x).
2. Install the **libraries**:
   - **ArduinoNunchuk** by Gabriel Bianconi. It is not in the Library Manager. Download [the repository](https://github.com/GabrielBianconi/arduino-nunchuk), copy its `ArduinoNunchuk/` folder into your sketchbook's `libraries/` folder (e.g. `~/Documents/Arduino/libraries/`) and restart the IDE. `remote/nunchuck_read` and `experimental/nrf24/nrf_nunchuk` need it.
   - **RF24** by TMRh20, from the Library Manager. Only the `experimental/nrf24/` sketches need it.
   - `Wire` and `SPI` come with the IDE. The robot firmware needs no extra libraries.
3. **Flash** the two boards:
   - Robot: open `robot/holonomic_motor_v3/holonomic_motor_v3.ino` and choose board **Arduino Mega or Mega 2560**.
   - Remote: open `remote/nunchuck_read/nunchuck_read.ino` and choose the remote's board (e.g. Arduino Uno / Nano).
4. **Pair the Bluetooth modules.** Both sketches talk at **115200 baud**, so set both modules to that speed and pair them. With HC-05s in AT mode, run `AT+UART=115200,0,0` on both. Then, on the remote's module, run `AT+ROLE=1`, `AT+CMODE=0` and `AT+BIND=<robot module address>`.

With [arduino-cli](https://arduino.github.io/arduino-cli/) instead of the IDE (libraries are installed as above):

```sh
arduino-cli core install arduino:avr
arduino-cli compile --fqbn arduino:avr:mega robot/holonomic_motor_v3
arduino-cli upload  --fqbn arduino:avr:mega -p <port> robot/holonomic_motor_v3   # find <port> with: arduino-cli board list
arduino-cli compile --fqbn arduino:avr:nano remote/nunchuck_read                 # or arduino:avr:uno
```

## Driving

### With the Nunchuk

| Input | Robot |
|---|---|
| Joystick | slides in that direction; speed follows how far the stick is pushed |
| Hold **C** + tilt left/right | rotates in place (can be combined with the stick) |
| Stick centered, **C** released | all wheels brake |
| **Z** | unused |

The robot ignores stick movements under about 15% (magnitude 75 out of 500).

### From the Serial Monitor (USB)

Open the Serial Monitor at **115200 baud** and set the line ending to **No line ending**. Otherwise the robot reads each newline as a command and prints `Invalid option entered.` Turn the remote off first: each packet it sends replaces the last keyboard command, and an idle stick means brake.

| Key | Action | Prints |
|---|---|---|
| `w` | drive forward: `calcMotors(0, 500, 0)` | `Majuuu` (*maju* = forward) |
| `s` | drive backward: `calcMotors(0, -500, 0)` | `mundurrr` (*mundur* = backward) |
| `a` | drive left: `calcMotors(500, 0, 0)`, same as `d` (see [Known issues](#known-issues)) | `Kirii` (*kiri* = left) |
| `d` | drive right: `calcMotors(500, 0, 0)` | `Kanannn` (*kanan* = right) |
| `2` / `3` | all motors CW / CCW at the set speed, which **spins the robot in place** | `Forward` / `Reverse` |
| `+` / `-` | speed ±10 (0–255, default 150), used by `2` / `3` | `Speed +: …` / `Speed -: …` |
| `1` | brake all motors | `Stop` |
| `4` | listed as "READ CURRENT" but not implemented | `Invalid option entered.` |

Every drive command also prints the computed vector and each wheel's PWM value and direction. This helps when you check wheel directions with the robot lifted off the ground.

## Under the hood

### Packet format (remote → robot)

```text
$<x>,<y>,<z>\r\n          e.g.  $0,500,0    $-230,120,0    $0,0,-400
```

| Field | Computed on the remote | Range | Meaning |
|---|---|---|---|
| `x` | `map(analogX, 129, 225, 0, 500)` | −500 … 500 | stick left … right |
| `y` | `map(analogY, 129, 225, 0, 500)` | −500 … 500 | stick back … forward |
| `z` | `map(accelX, 280, 680, -500, 500)` while **C** is held, otherwise `0` | −500 … 500 | rotation |

The stick's raw center (≈129) maps to 0, and every value is clamped to ±500. The robot waits for `$`, reads up to `\n` (at most 16 bytes) and parses the values with `sscanf("%d,%d,%d")`.

### Kinematics

`calcMotors()` in `robot/holonomic_motor_v3`. The three wheels sit 120° apart. Each wheel's speed is the desired velocity projected onto that wheel's drive direction, plus the rotation term:

```text
vx = y,  vy = x         (the code gets these via atan2 + magnitude; the magnitude also feeds the deadzone)

w0 = -vx                     + Z   -> Motor 1   wheel drive direction (-1,    0   )
w1 = 0.5*vx - (sqrt3/2)*vy   + Z   -> Motor 2   wheel drive direction (0.5, -sqrt3/2)
w2 = 0.5*vx + (sqrt3/2)*vy   + Z   -> Motor 3   wheel drive direction (0.5, +sqrt3/2)

direction = CCW if w < 0, else CW
PWM       = map(|w|, 0, 600, 0, 255)
```

### Tuning

These settings are at the top of `holonomic_motor_v3.ino` unless noted.

| Name | Default | Purpose |
|---|---|---|
| `trim1` … `trim3` | `0` | per-motor PWM offset, to even out mismatched motors |
| `kz` | `0.5` | meant to scale rotation, but currently has no effect (see below) |
| `usSpeed` | `150` | speed used by the `2` / `3` test commands |
| `75.0f` in `calcMotors()` | `75` | deadzone: smaller stick magnitudes mean stop |
| `600` in `map(…, 0, 600, 0, 255)` | `600` | wheel speed that equals full PWM |
| `CS_THRESHOLD` | `15` | current-sense limit left over from the shield example; unused |

## Known issues

Found during a code read-through in December 2026. None of these are fixed yet.

1. **Wheel PWM wraps around at high demand.** In `calcMotors()`, `(byte) map(abs(w), 0, 600, 0, 255)` goes past 255 with a diagonal stick (|w| reaches ≈683) or with movement and rotation together (up to ≈1183). The cast to `byte` then wraps (e.g. 290 → 34), so the wheel that should be fastest slows down. The `> 255` / `< 0` checks after it can never be true for a `byte`. Fix: wrap the result in `constrain(…, 0, 255)` before the cast.
2. **Rotation ignores `kz` and the `z` argument.** `z = z * kz;` scales the local `z`, but the wheels add the global `Z`, the last value received over Bluetooth. As a result, rotation runs at full, unscaled strength, and the keyboard `w`/`a`/`s`/`d` tests pick up any rotation the remote sent last.
3. **`a` and `d` both call `calcMotors(500, 0, 0)`.** "Left" and "right" move the same way. `a` should probably be `-500`.
4. **The Y clamp writes to `x`.** `if (y > 500) x = 500;` (and the `-500` case) should assign `y`. This does no harm with the stock remote, which already clamps.
5. **Menu item `4. READ CURRENT` isn't implemented**, and `CS_THRESHOLD` is unused.
6. **The serial link can be overrun.** The remote sends packets as fast as 115200 baud allows. While driving, the robot prints about 100 bytes of debug output per packet, so it can fall behind and drop bytes. `delay(20)` in the remote's `loop()` (and/or fewer debug prints) should help. Separately, `readBytesUntil('\n', rxData, 16)` can fill the whole 16-byte buffer with no terminating `\0` when a packet arrives garbled; use `sizeof(rxData) - 1` instead.

## nRF24L01 experiment (`experimental/nrf24/`)

An attempt to replace Bluetooth with nRF24L01 radios. It is **not connected to the robot firmware**: the receiver only prints what it gets.

- **`nrf_nunchuk`** (transmitter) maps the stick to roughly −100…100 (unclamped) and sends **x and y as two separate `int` packets** to address `"00001"`. It prints debug output at 9600 baud.
- **`receiver_holonomic`** (receiver test) reads two packets per `radio.available()`, swaps them (`joyX = y`, `joyY = x`) and prints them at 9600 baud. It is adapted from the HowToMechatronics nRF24L01 tutorial.

Wiring is the same at both ends:

- CE → D7 and CSN → D8.
- SCK / MOSI / MISO → hardware SPI: D13 / D11 / D12 on an Uno or Nano, D52 / D51 / D50 on a Mega.
- VCC → **3.3 V**. A 10 µF capacitor across VCC and GND helps stability.

To finish it:

1. Send `x, y, z` as **one** struct packet. Two separate packets can get out of step.
2. Use the robot's ±500 scale.
3. On the Mega, call `calcMotors()` with the received values.

## Credits

- **Rafdy Amestira** with **Rendy Devara**: robot and firmware.
- [ArduinoNunchuk](https://github.com/GabrielBianconi/arduino-nunchuk) by Gabriel Bianconi: the Nunchuk library. `remote/nunchuck_read` started from its demo sketch.
- [RF24](https://github.com/nRF24/RF24) by TMRh20: the nRF24L01 library.
- [HowToMechatronics](https://howtomechatronics.com) (Dejan Nedelkovski): the nRF24L01 receiver example.
- The motor-driver code (`motorGo()` and the serial menu) is adapted from the VNH2SP30 Monster Moto Shield example.
