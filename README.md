# Question 4 — Input Signal Analysis and Switch Status Design

## Assumption

The green circle mentioned in the question is not visible in the provided snapshot. Based on the circuit topology, I will assume **Circuit 1 is the switch interface**.

The two circuits should not be treated the same way in firmware. Circuit 1 looks like a low-voltage switch input with hardware pull-down and RC filtering. Circuit 2 uses a large resistor divider and appears to condition a much higher input voltage, potentially an AC-related status signal.

---

## Circuit 1

Circuit 1 contains:

- R19 = 22 kΩ to ground;
- C14 = 100 nF;
- R20 = 1 kΩ series resistor;
- C15 = 100 nF;
- BAT54S clamp to the 0 V / 5 V rails.

R19 defines the inactive state. If the external contact is open, the input is pulled to ground, so the expected logical state is LOW.

The R-C network provides hardware filtering. Using R19 and C14 as a first-order estimate:

`τ = R × C = 22 kΩ × 100 nF ≈ 2.2 ms`

This helps reject short disturbances, but it does not remove the need for software debounce if the source is a mechanical switch.

R20 limits current into the protected node during transients, while the BAT54S clamps the signal close to the supply rails.

### MCU pin configuration

I would configure the MCU pin as:

- digital GPIO input;
- high-impedance input;
- internal pull-up disabled;
- internal pull-down disabled.

The external 22 kΩ resistor already defines the inactive level.

One point must be checked before implementation: the protection network is referenced to **5 V**. If the MCU operates at 3.3 V, the GPIO must either be 5 V tolerant or the interface must be adapted. The GPIO absolute maximum rating and VIH/VIL limits should be confirmed in the MCU datasheet.

### Software filtering

For a mechanical switch, I would use a simple time-based debounce.

```mermaid
flowchart LR
    A[Read GPIO] --> B{State changed?}
    B -->|No| A
    B -->|Yes| C[Start debounce]
    C --> D{Stable long enough?}
    D -->|No| A
    D -->|Yes| E[Accept new state]
```

A practical starting point is a 1 ms sampling period and approximately 20 ms of stability before accepting a transition. The final value should be adjusted to the actual switch specification and response-time requirement.

---

## Circuit 2

Circuit 2 has a different purpose and should be analyzed separately.

R56, R57 and R58 form 450 kΩ in series. Together with R59 = 5.6 kΩ, they form a large voltage divider:

`Vout / Vin = 5.6 kΩ / (450 kΩ + 5.6 kΩ) ≈ 0.0123`

So the conditioned node receives only about **1.23% of the input voltage** before clamping.

This strongly suggests that Circuit 2 is designed for a much higher input voltage than Circuit 1. It could be related to AC mains sensing, but the source voltage is not specified in the provided snapshot, so I would treat that as an inference rather than a confirmed requirement.

The use of three 150 kΩ resistors instead of a single 450 kΩ resistor also distributes voltage and power stress across multiple components.

C2 provides high-frequency filtering, D14 clamps the conditioned signal, and R61 limits current toward the MCU input.

### MCU pin configuration

If the conditioned voltage guarantees valid digital levels over the complete input range, I would configure the MCU pin as:

- digital GPIO input;
- rising-edge interrupt enabled;
- internal pull-up disabled;
- internal pull-down disabled.

The digital threshold must be checked carefully. The minimum expected signal at the output of the divider must remain above the MCU VIH limit with enough margin. If that cannot be guaranteed, an ADC or comparator-based solution would be more appropriate than trying to compensate in software.

### Software filtering

If Circuit 2 represents an AC status signal, the firmware should not interpret the instantaneous GPIO level as ON or OFF. The signal will naturally cross the digital threshold periodically.

Instead, I would validate the presence of a periodic signal.

```mermaid
flowchart LR
    A[Rising edge] --> B[Save timestamp]
    B --> C[Check period]
    C --> D{Period valid?}
    D -->|No| E[Reject pulse]
    D -->|Yes| F[Count valid pulse]
    F --> G{Enough pulses?}
    G -->|Yes| H[Signal present]
```

For a 50 Hz source, the period is about 20 ms. For 60 Hz, it is about 16.7 ms.

A reasonable strategy would be:

- require several consecutive valid pulses before declaring the signal present;
- declare the signal absent only after a timeout with no valid pulses.

The exact limits should be derived from the expected line frequency, component tolerances and required detection time.

---

## Circuit Comparison

| Item | Circuit 1 | Circuit 2 |
|---|---|---|
| Likely function | Low-voltage switch input | High-voltage status input |
| Main conditioning | Pull-down + RC filter | Large resistor divider + RC filter |
| Clamp | BAT54S to 0/5 V | BAT54S to 0/5 V |
| MCU mode | Digital GPIO | Digital GPIO / EXTI if thresholds are valid |
| Software treatment | Debounce | Period validation + timeout |
| Internal pull resistor | Disabled | Disabled |

---

# Switch Status Reading — Design

## Objective

Provide a stable logical status for the switch connected to Circuit 1.

The application shall expose two states:

- `SWITCH_OFF`
- `SWITCH_ON`

Short transients and contact bounce shall not be propagated to the application.

## Hardware Interface

The conditioned output from Circuit 1 is connected to a digital MCU input.

The GPIO shall be configured with no internal pull resistor because R19 already defines the inactive level.

Before implementation, the maximum voltage at the conditioned output shall be checked against the MCU GPIO ratings, especially if the MCU uses a 3.3 V supply while the clamp is referenced to 5 V.

## Sampling

The switch input shall be sampled periodically. A 1 ms task is sufficient as an initial design value.

I would not use a GPIO interrupt for this signal unless there is a specific low-power or latency requirement. A mechanical switch is slow compared with the processor, and periodic sampling avoids unnecessary interrupt activity during contact bounce.

## Debounce Logic

When the sampled GPIO value differs from the validated switch state, the firmware starts a debounce timer.

The transition is accepted only if the new value remains unchanged for the complete debounce interval.

```mermaid
stateDiagram-v2
    [*] --> OFF
    OFF --> CHECK_ON: GPIO HIGH
    CHECK_ON --> OFF: GPIO LOW
    CHECK_ON --> ON: Stable HIGH
    ON --> CHECK_OFF: GPIO LOW
    CHECK_OFF --> ON: GPIO HIGH
    CHECK_OFF --> OFF: Stable LOW
```

An initial debounce interval of approximately 20 ms can be used and then validated on the real hardware.

## Startup

At startup, the first sample should not immediately be published as a valid switch state.

The input should remain stable for one complete debounce interval before the initial `SWITCH_ON` or `SWITCH_OFF` state is reported.

## Validation

The implementation should be tested with:

- switch open at startup;
- switch closed at startup;
- normal switching;
- mechanical bounce;
- short transient pulses;
- repeated fast switching;
- electrical noise;
- minimum and maximum supply conditions.

The actual GPIO voltage should also be measured on hardware to confirm that LOW and HIGH levels remain inside the guaranteed MCU thresholds.

---

## Conclusion

Circuit 1 and Circuit 2 require different firmware treatment.

Circuit 1 behaves like a stable switch input and should use periodic GPIO sampling with time-based debounce.

Circuit 2 appears to condition a much higher voltage. If it is used for AC status detection, the firmware should determine signal presence from valid periodic pulses and a timeout rather than from the instantaneous GPIO level.

In both circuits, the external hardware already defines the signal level, so internal pull resistors should normally remain disabled.

The final GPIO configuration must always be checked against the actual conditioned voltage and the MCU input ratings before implementation.