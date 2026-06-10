# Controller Emulation Modes

The Raspberry Pi server can emulate three different controller profiles. Each mode has different trade-offs.

## Comparison

| Feature | Legacy 8-byte mode | Modern 64-byte mode | PS3-compatible mode |
|---------|--------------------|---------------------|---------------------|
| HID report size | 8 bytes | 64 bytes | 19 bytes |
| USB profile | HORI-style gamepad | Nintendo Pro-style gamepad | PS3 HID gamepad |
| USB product ID | `0F0D:0092` | `057E:2009` | `054C:0268` |
| Buttons, D-Pad, Sticks | Yes | Yes | Yes |
| Latency | Lowest | Low | Low |
| Gyroscope / accelerometer | No | Yes | No |
| Rumble | No | Yes, bidirectional | No |
| Macros | Yes | Yes | Yes |
| SPI flash / calibration | No | Yes | No |
| Built-in gadget setup | Yes | Yes | Yes |

## Legacy Mode

Legacy mode exposes the original 8-byte HORI-style HID gadget.

Use it when:

- You only need basic buttons, D-Pad, and analog sticks.
- Lowest possible latency is your top priority.
- You do not need gyro or rumble.

```bash
sudo ./ns-backend -hori
```

`-legacy` is also accepted as an alias:

```bash
sudo ./ns-backend -legacy
```

## Modern Mode

Modern mode is the default. It exposes the 64-byte Nintendo Pro-style controller path with the advanced feature path enabled.

Use it when:

- You want gyro aiming in supported games.
- You want rumble feedback on your PC controller.
- You want player LEDs to show active ports.

```bash
sudo ./ns-backend
```

## PS3-Compatible Mode

PS3-compatible mode exposes a 19-byte UnoJoy-style HID gamepad report based on the Arduino `GamepadPS3HID` sketch. It maps the existing inputs to the PS3 button layout:

- Bottom face button: Cross
- Right face button: Circle
- Left face button: Square
- Top face button: Triangle
- `L/R`: `L1/R1`
- `ZL/ZR`: `L2/R2`
- `Minus/Plus`: Select/Start
- Home: PS

Use this mode for hosts that do not understand the Nintendo Pro Controller USB protocol, including many Windows PC paths that only want a plain HID gamepad.

```bash
sudo ./ns-backend -ps3
```

PS3 mode does not currently provide gyro, accelerometer, or rumble output.

## Gyro & Rumble Requirements

Gyro and rumble require both server and client support:

| Side | Requirements |
|------|--------------|
| Server | Run the default modern 64-byte mode |
| PC Client | Must use the extended UDP protocol |
| PC Controller | Must support gyro, rumble, or both |

Platform-specific gyro support:

- Desktop clients: SDL3 `SDL_GetGamepadSensorData`
- Browser: Gamepad API (`pose.angularVelocity`, `pose.linearAcceleration`)

Gyro and rumble are not available in legacy or PS3-compatible mode.
