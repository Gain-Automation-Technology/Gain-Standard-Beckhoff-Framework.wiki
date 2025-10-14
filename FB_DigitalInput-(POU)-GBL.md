# FB_DigitalInput (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/IO/DigitalInput/FB_DigitalInput.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/IO/DigitalInput/FB_DigitalInput.TcPOU)

## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [Outputs](#outputs)
- [Locals](#locals)
- [Methods](#methods)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class FB_DigitalInput {
        +i_stConfig: ST_DigitalInput_Config
        +q_bStaInput: BOOL
        +q_bStaInputRaw: BOOL
        +q_bStaInputOsr: BOOL
        +q_bStaInputOsf: BOOL
        +q_bStaInputRawOsr: BOOL
        +q_bStaInputRawOsf: BOOL
        +m_Filter()
        +m_Main()
        +m_SimulationOff()
        +m_SimulationOn()
        +m_AddHmi(): BOOL
        +p_bStaValue
        +p_bStaValueOsf
        +p_bStaValueOsr
    }

    class FB_Base {
    }

    FB_DigitalInput --|> FB_Base : extends

    class ITF_IO_DigitalInput {
        <<interface>>
    }

    FB_DigitalInput ..|> ITF_IO_DigitalInput : implements
```

## Relationships

### Inheritance/Extension

- Extends: [FB_Base](FB_Base-%28POU%29-GBL)
### Interfaces/Implements

- Implements: `ITF_IO_DigitalInput`

## Related Components

This POU uses the following components:- `ST_DigitalInput_Config`

## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_stConfig` |[ST_DigitalInput_Config](ST_DigitalInput_Config-%28DUT%29-GBL)| `` | Config Interface |

## Outputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `q_bStaInput` |`BOOL`| `` | value input (can be inverted) |
| `q_bStaInputRaw` |`BOOL`| `` | Raw value input (can be inverted), without filtering and delays |
| `q_bStaInputOsr` |`BOOL`| `` | one shot rising edge value input |
| `q_bStaInputOsf` |`BOOL`| `` | one shot falling edge value input |
| `q_bStaInputRawOsr` |`BOOL`| `` | one shot rising edge raw value input |
| `q_bStaInputRawOsf` |`BOOL`| `` | one shot falling edge raw value input |

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_bStaInput` |`BOOL`| `` | Raw (inverted) input |
| `s_bStaInputFiltered` |`BOOL`| `` | Filtered input |
| `s_bStaInputPrev` |`BOOL`| `` |  |
| `s_tonShiftTime` |`TP`| `` | Shiftondelay |
| `s_tmShiftDuration` |`TIME`| `` | Shift signal duration |
| `s_osrStaInputFilt` |`R_TRIG`| `` |  |
| `s_osfStaInputFilt` |`F_TRIG`| `` |  |
| `s_bStaSimulation_On` |`BOOL`| `` | Simulation |
| `s_bActSimulation_Value` |`BOOL`| `` | value for testing |


## Methods

<details>
<summary><strong>m_Filter</strong></summary>

Filter the input value by shift, on-delay and off-delay times 
Returns filtered value 
NOTE: When the Shift time is set to, for example, 60s, then only the first osr and osf signal during the shift time is used. 
The other osr and osf signals during the 60s are ignored! Loss of signals is possible!

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bValue` | `BOOL` | INPUT |  |

</details>

<details>
<summary><strong>m_Main</strong></summary>

Main method of the FB

</details>

<details>
<summary><strong>m_SimulationOff</strong></summary>

Method to turn the simulation off and reset simulation value.
Returns TRUE if simulation is turned OFF.

</details>

<details>
<summary><strong>m_SimulationOn</strong></summary>

Method to turn the simulation on and set simulation value with i_bValue.
Returns TRUE if simulation is turned ON.

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bValue` | `BOOL` | INPUT |  |

</details>

## Properties

<details>
<summary><strong>p_bStaValue</strong></summary>

```st
PROPERTY p_bStaValue
```

</details>

<details>
<summary><strong>p_bStaValueOsf</strong></summary>

```st
PROPERTY p_bStaValueOsf
```

</details>

<details>
<summary><strong>p_bStaValueOsr</strong></summary>

```st
PROPERTY p_bStaValueOsr
```

</details>

<details>
<summary><strong>p_bStaValueRaw</strong></summary>

```st
PROPERTY p_bStaValueRaw
```

</details>

<details>
<summary><strong>p_bStaValueRawOsf</strong></summary>

```st
PROPERTY p_bStaValueRawOsf
```

</details>

<details>
<summary><strong>p_bStaValueRawOsr</strong></summary>

```st
PROPERTY p_bStaValueRawOsr
```

</details>

<details>
<summary><strong>p_rstConfig</strong></summary>

```st
PROPERTY p_rstConfig
```

</details>

