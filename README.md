# RC Filter Simulations - LTspice

## Low-Pass Filter

### Circuit
```
Vin ──[R 15.9k]──┬── Vout
                [C 10n]
                 │
                GND
```

### Component Values
| Component | Value |
|---|---|
| R1 | 15.9kΩ |
| C1 | 10nF |

### Transfer Function Derivation
Using voltage divider rule:

$$H(s) = \frac{Z_C}{R + Z_C} = \frac{\frac{1}{sC}}{R + \frac{1}{sC}} = \frac{1}{1 + sRC}$$

### Cutoff Frequency
$$f_c = \frac{1}{2\pi RC} = \frac{1}{2\pi \times 15900 \times 10 \times 10^{-9}} \approx 1\text{ kHz}$$

---

## Band-Pass Filter (1kHz to 10kHz)

### Circuit
```
Vin──[C1 10n]──[R1 16k]──┬──[R2 1.6k]──Vout
                         GND    │
                               [C2 10n]
                                │
                               GND
```

### Component Values
| Component | Value |
|---|---|
| R1 | 16kΩ |
| C1 | 10nF |
| R2 | 1.6kΩ |
| C2 | 10nF |

### Transfer Function Derivation

$$H(s) = H_{HP}(s) \times H_{LP}(s)$$

**High-Pass section:**
$$H_{HP}(s) = \frac{sR_1C_1}{1 + sR_1C_1}$$

**Low-Pass section:**
$$H_{LP}(s) = \frac{1}{1 + sR_2C_2}$$

**Combined:**
$$H(s) = \frac{sR_1C_1}{(1 + sR_1C_1)(1 + sR_2C_2)}$$

### Cutoff Frequencies

**Lower cutoff (1kHz):**
$$f_{c1} = \frac{1}{2\pi R_1 C_1} = \frac{1}{2\pi \times 16000 \times 10 \times 10^{-9}} \approx 1\text{ kHz}$$

**Upper cutoff (10kHz):**
$$f_{c2} = \frac{1}{2\pi R_2 C_2} = \frac{1}{2\pi \times 1600 \times 10 \times 10^{-9}} \approx 10\text{ kHz}$$