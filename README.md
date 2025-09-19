# Two-Stage CMOS Operational Amplifier Design 
## 45nm Technology Implementation with Miller Compensation

### Project Overview
Design and implementation of a high-performance two-stage CMOS operational amplifier in GPDK45 technology, featuring Miller compensation with zero-nulling resistor for enhanced stability. The project demonstrates a complete analog IC design flow from specifications through post-layout verification.


### Key Features
- **Technology**: GPDK45 (45nm CMOS)
- **Supply Voltage**: 1.2V nominal
- **Architecture**: Two-stage differential-input single-ended output
- **Compensation**: Miller with Rz zero-nulling resistor
- **Load Capability**: 2pF || 10kΩ

### Performance Highlights

| Parameter | Achieved Value | Unit |
|-----------|---------------|------|
| DC Gain | 59.44 | dB |
| GBW | 67.96 | MHz |
| Phase Margin | 61.7 | degrees |
| Slew Rate | 67.4/41.1 | V/µs |
| Input Noise @1kHz | 311 | nV/√Hz |
| Power Consumption | 120 | µW |
| Layout Area | 10,200 | µm² |



## Design Methodology

### 1. Architecture Selection
Two-stage Miller-compensated topology selected for optimal trade-off between gain, bandwidth, and stability in low-voltage operation.

![Schematic Diagram](Images/Schematic.png)

**Key advantages:**
- Superior output swing compared to cascode architectures
- Predictable compensation with established design equations
- Suitable for 1.2V supply with adequate headroom

### 2. Circuit Implementation

#### Transistor Sizing
| Device | W/L Ratio | Function |
|--------|-----------|----------|
| Input Pair (NM0/NM1) | 50µm/180nm | Differential input |
| Active Loads (PM0/PM1) | 40µm/1.8µm | PMOS loads |
| Second Stage (NM5) | 10µm/2.7µm | Output driver |
| Compensation | Cc=2.5pF, Rz=4.2kΩ | Stability |

### 3. Simulation Results

#### AC Response
![Bode Plot](Images/AC_Analysis_db_GBW_PM.png)

Open-loop frequency response showing:
- DC gain: 59.44dB
- Unity-gain frequency: 67.96MHz
- Phase margin: 61.7°

#### Transient Response
![Step Response](Images/Transient_Analysis.png)

Unity-gain step response (0.6V to 0.9V):
- Rising slew rate: 67.42V/µs
- Falling slew rate: 41.14V/µs
- 0.1% settling time: 20ns

#### Monte Carlo Analysis
![Monte Carlo Histogram](Images/Montecarlo_analaysis.png)

Statistical analysis (N=200 runs):
- Input offset: µ=0.015mV, σ=0.434mV
- Yield: 100% with relaxed specifications

### 4. Physical Layout

![Layout Implementation](Images/opamp_layout_latest.png)

**Layout features:**
- Area: 38µm × 46µm
- Interdigitated input pair for matching
- Common-centroid current mirrors
- Guard rings for noise isolation
- DRC/LVS clean

## Installation & Setup

### Prerequisites
- Cadence Virtuoso IC617 or later
- GPDK45 Process Design Kit
- Spectre simulator license
- Calibre for DRC/LVS


## Verification Results

### DRC/LVS Status
✅ **DRC**: Clean (0 violations)  
✅ **LVS**: Matched   
✅ **ERC**: No issues  

### PVT Corners Performance

| Corner | Temp | VDD | Gain | GBW | PM |
|--------|------|-----|------|-----|----|
| TT | 27°C | 1.2V | 59.4dB | 68.0MHz | 61.7° |
| SS | -40°C | 1.0V | 54.7dB | 79.8MHz | 63.7° |
| FF | 125°C | 1.2V | 58.3dB | 44.8MHz | 62.3° |

## Known Issues & Limitations

### Current Limitations
- **CMRR**: 51.3dB (below 70dB target) - Limited by tail current source output impedance
- **PSRR**: 36.6dB (below 60dB target) - Requires improved biasing network
- **Yield**: 77.5% for original 0.1% CL error spec (relaxed to 0.23% for 100% yield)

### Proposed Improvements
1. Implement cascoded tail source for CMRR enhancement
2. Add PTAT bias generation for temperature stability
3. Increase input pair area for improved matching
4. Consider fully-differential architecture for better PSRR

## Tools & Resources

### Design Tools
- **Schematic Capture**: Cadence Virtuoso Schematic Editor
- **Simulation**: Spectre APS
- **Layout**: Virtuoso Layout Suite
- **Verification**: Pegasus DRC/LVS/PEX
- **Waveform Viewer**: ViVA

### References
1. Razavi, B. "Design of Analog CMOS Integrated Circuits," 2nd Edition
2. Allen & Holberg, "CMOS Analog Circuit Design," 3rd Edition
3. GPDK45 Design Manual v1.4


## Authors

- **Kruthi Narayana Swamy** - *Initial design and implementation*
  - Email: narayanaswamy.k@northeastern.edu
  - LinkedIn: https://www.linkedin.com/in/kruthi-narayana-swamy/


## Acknowledgments

- Northeastern University ECE Department
- Professor Yong Bin Kim for technical guidance
- GPDK45 PDK provided by Cadence Design Systems


## Contact

For questions or support, please open an issue or contact:
- Email: narayanaswamy.k@northeastern.edu
---

### Quick Performance Summary

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
     Two-Stage Op-Amp @ 45nm GPDK
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  Gain:        59.44 dB    ✓
  Bandwidth:   67.96 MHz   ✓
  Phase Margin: 61.7°      ✓
  Power:       120 µW      ✓
  Area:        0.01 mm²    
  FOM:         1.13 MHz·pF/µW
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

**Last Updated**: September 2025 
**Version**: 1.0.0  
**Status**: Verified and DRC/LVS Clean