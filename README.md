# STM32G474 + DRV8323RS Motor Controller

## System Overview
* **Target Hardware:** STM32G474 (Nucleo/Custom) + DRV8323RS
* **Nominal Voltage:** 24V DC
* **Continuous Current:** 10A
* **PWM Frequency:** 100 kHz
* **Control Loop:** Field Oriented Control (FOC)

## Hardware Architecture

### 1. Microcontroller (STM32G474)
* **Core:** Cortex-M4 @ 170 MHz
* **Timer Peripheral:** HRTIM1 (High-Resolution Timer)
* **ADC Strategy:** Injected conversion triggered by HRTIM1 Compare event (Center-aligned)

### 2. Gate Driver (DRV8323RS)
* **Interface:** SPI (for configuration) + 6x PWM (for control)
* **Variant:** RS (Integrated Buck Regulator for 3.3V logic)
* **Current Sensing:** 3x Internal CSAs (Low-side)

---

## Pin Configuration (Typical Mapping)

| Signal Name | DRV Pin | STM32 Function | Description |
| :--- | :--- | :--- | :--- |
| **INHA** | INHA | HRTIM_CHA1 | High-Side PWM Phase A |
| **INLA** | INLA | HRTIM_CHA2 | Low-Side PWM Phase A |
| **INHB** | INHB | HRTIM_CHB1 | High-Side PWM Phase B |
| **INLB** | INLB | HRTIM_CHB2 | Low-Side PWM Phase B |
| **INHC** | INHC | HRTIM_CHC1 | High-Side PWM Phase C |
| **INLC** | INLC | HRTIM_CHC2 | Low-Side PWM Phase C |
| **nSCS** | nSCS | GPIO Output | SPI Chip Select |
| **SCLK** | SCLK | SPI_SCK | SPI Clock |
| **SDI** | SDI | SPI_MISO | Data In (STM32 RX) |
| **SDO** | SDO | SPI_MOSI | Data Out (STM32 TX) |
| **ENABLE** | ENABLE | GPIO Output | Driver Enable (Active High) |
| **nFAULT** | nFAULT | GPIO Input (ExtI) | Fault Interrupt (Active Low) |
| **SOA/B/C** | SOx | ADCx_INx | Current Sense Analog Output |

---

## Firmware Configuration

### 1. HRTIM Settings (100 kHz)
* **Master Timer:** Enabled (Synchronization source)
* **Time Base:** 10 µs Period (100 kHz)
* **Deadtime:** Inserted via HRTIM hardware unit (Recommended: > 50ns)
* **ADC Trigger:** * Source: HRTIM_CMP1 (Set to counter reset/center)
    * Target: ADC Injected Group (Simultaneous sampling)

### 2. DRV8323RS Register Settings (SPI)
* **Driver Control (Addr 0x02):** `0x00` (6x PWM Mode)
* **Gate Drive HS/LS (Addr 0x03/0x04):**
    * `IDRIVE_P`: Adjusted for 100kHz switching loss vs ringing (Start: 260mA)
    * `IDRIVE_N`: Adjusted for turn-off speed (Start: 520mA)
* **OCP Control (Addr 0x05):**
    * `TRETRY`: 4ms
    * `DEAD_TIME`: 100ns (Must match or exceed MCU deadtime)
    * `VDS_LVL`: Set to accommodate 10A through R_DS(on)
* **CSA Control (Addr 0x06):**
    * `CSA_GAIN`: Set based on max current and ADC range (e.g., 20V/V for 3.3V range)
    * `VREF_DIV`: 1 (Bidirectional mode, VREF/2 bias)

---

## Initialization Sequence

1.  **Power Up:** Apply 24V to VM.
2.  **MCU Init:** Initialize HAL, Clocks (170MHz), GPIO, SPI, ADC, and HRTIM.
3.  **Enable Driver:** Wait **2ms** (t_SPI_READY).
4.  **SPI Config:** Write registers 0x02 through 0x06. Read back to verify.
5.  **Offset Calibration:**
    * Keep PWM OFF.
    * Trigger `CAL` bit in DRV8323 (or auto-calibrate internally).
    * Measure ADC offset values for Zero-Current.
6.  **Start Loop:** Enable HRTIM outputs (Main Outputs Enable).

## Safety Notes
* **100 kHz Note:** Ensure MOSFETs have low Q_g (Gate Charge) to minimize switching losses at this frequency.
* **Layout:** Keep `SOA/B/C` traces differential and short.
