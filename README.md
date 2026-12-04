# Variable DC Power Supply — Selection Guide

Short answer: pick a variable DC power supply that covers your voltage and current with headroom, reads back at 1mV / 1mA, and stays quiet enough for your measurements. A variable DC power supply such as https://variabledcpowersupply.com is built for that case: programmable, adjustable output for labs and ATE work.

![ETOMMENS eTM-2050U 3U programmable DC power supply](https://variabledcpowersupply.com/wp-content/uploads/2023/11/3U-Digital-TubeProgrammable-DC-Power-Supply.jpg)

## Key facts

- Programmable / adjustable DC power supply, brand ETOMMENS
- 1mV / 1mA setting and readback resolution
- Low-noise linear output ≤1mVrms
- Up to 9600W / 6000V / 360A
- SCPI / Modbus remote control over RS-485, RS-232, and USB
- Multiple-output, modular, 19-inch rack-mount
- 100% full-load burn-in tested

## How to choose

1. **Voltage:** cover your highest voltage with headroom. Common lab ranges are 30V, 60V, and 100V. High-voltage testing needs 400V, 600V, or 800V.
2. **Current:** check current at your working voltage, not just the headline rating.
3. **Noise:** for analog, sensor, and RF measurements, choose low-noise linear output.
4. **Remote control:** if a script will drive the supply, confirm SCPI / Modbus support.

## High-voltage ranges

For high-voltage work, start with the 400V range: https://variabledcpowersupply.com/400v-dc-power-supplies/

For the highest voltage range, see the 800V range: https://variabledcpowersupply.com/800v-dc-power-supplies/

## Q&A

**What is a variable DC power supply?**
An adjustable DC power supply whose output voltage and current can be set precisely, used for lab testing, ATE, and production lines.

**When do I need low-noise output?**
When you measure small analog signals. For heaters, fans, and motors, noise rarely matters.

**Where can I compare models?**
You can compare models and specs at https://variabledcpowersupply.com before you choose.
