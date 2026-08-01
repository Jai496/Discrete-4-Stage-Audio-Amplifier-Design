# Discrete 4-Stage Audio Amplifier

A fully discrete four-stage BJT audio amplifier designed, simulated, analyzed, and physically implemented to amplify low-amplitude audio signals (5–10 mV) and drive an 8–10 Ω speaker.

The design integrates analog circuit design, frequency response optimization, power amplification, and hardware validation to achieve high voltage gain with low distortion.


## Overview

This project implements a complete audio amplification chain consisting of four cascaded analog stages:

1. Differential BJT Pre-Amplifier
2. Common-Emitter Voltage Gain Stage
3. Active Band-Pass Filter
4. Class-AB Push-Pull Power Amplifier

The amplifier was first designed and verified in LTSpice before being assembled and experimentally validated as a complete hardware prototype.


## Objectives

- Amplify microphone-level signals (5–10 mV)
- Achieve approximately **500× voltage gain**
- Operate across the audible frequency range (20 Hz–20 kHz)
- Deliver approximately **1.5 W output power**
- Drive an **8–10 Ω speaker**
- Minimize distortion using a Class-AB output stage

## Design Highlights

### Differential Pre-Amplifier

- Differential BJT amplifier for initial signal amplification
- High common-mode noise rejection
- Stable biasing for low-noise operation

### Common-Emitter Gain Stage

- High-gain CE amplifier
- AC coupled to adjacent stages
- Provides the majority of voltage amplification

### Active Band-Pass Filter

- Implemented using a UA741 operational amplifier
- Restricts amplification to the audible frequency range
- High input impedance and low output impedance

### Class-AB Power Amplifier

- Complementary emitter follower using **TIP31A** and **TIP32A**
- Diode-biased Class-AB operation
- Eliminates crossover distortion
- High current gain with near-unity voltage gain
- Designed to drive low-impedance speakers efficiently



## Simulation

Complete circuit verification was performed in **LTSpice**, including:

- DC operating point analysis
- AC frequency response
- Transient analysis
- FFT analysis
- THD estimation
- Slew rate measurement
- Individual stage verification
- End-to-end amplifier validation



## Hardware Implementation

The complete amplifier was physically assembled and experimentally validated.

Testing included:

- Individual stage verification
- Full system integration
- Oscilloscope measurements
- Audio playback through an external speaker
- Frequency response verification
- Practical gain measurements



## Results

### Voltage Gain

| Input Condition | Output | Gain |
|-----------------|--------|------|
| 5 mV @ 20 Hz | 4.5 V | **450×** |
| 5 mV @ 20 kHz | 4.7 V | **470×** |
| 10 mV @ 20 Hz | 9.0 V | **450×** |
| 10 mV @ 20 kHz | 9.2 V | **460×** |

### Voltage Gain (Speaker Connected)

| Input Condition | Output | Gain |
|-----------------|--------|------|
| 5 mV @ 20 Hz | 4.15 V | **415×** |
| 5 mV @ 20 kHz | 4.3 V | **430×** |
| 10 mV @ 20 Hz | 8.4 V | **420×** |
| 10 mV @ 20 kHz | 8.7 V | **435×** |

### Performance Metrics

- **Target Voltage Gain:** 500×
- **Measured Voltage Gain:** 450×–470×
- **Output Power:** Approximately **1.5 W**
- **Load Resistance:** 8–10 Ω
- **Peak Output Current:** ~400 mA
- **LTSpice THD:** ~6%
- **Measured Hardware THD:** **10.24%**
- **Measured Slew Rate:** **27.44 kV/s**
- **Maximum Theoretical Undistorted Frequency:** **436.7 kHz**



## Tools Used

- LTSpice
- Oscilloscope
- Function Generator
- Digital Multimeter


## Author

**Jai Srikar Medarametla**

B.Tech, Electronics and Communication Engineering  
International Institute of Information Technology, Hyderabad
