# FB_DigitalInput (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/IO/DigitalInput/FB_DigitalInput.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/IO/DigitalInput/FB_DigitalInput.TcPOU)

## Contents

- [Class Diagram](#class-diagram)
- [Locals](#locals)
- [Methods](#methods)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class FB_DigitalInput {
        +m_Filter()
        +m_Main()
        +m_Simulation()
        +m_AddHmi(): BOOL
        +p_bStaValue
        +p_bStaValueOsf
        +p_bStaValueOsr
    }

    class FB_BaseExt {
    }

    FB_DigitalInput --|> FB_BaseExt : extends

    class ITF_DigitalInput {
        <<interface>>
    }

    FB_DigitalInput ..|> ITF_DigitalInput : implements
```

## Relationships

### Inheritance/Extension

- Extends: [FB_BaseExt](FB_BaseExt-%28POU%29-GBL)
### Interfaces/Implements

- Implements: `ITF_DigitalInput`

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_itfConfig` |`ITF_DigitalInput_Config`| `s_fbConfig` | Configuration struct as an interface |
| `s_fbConfig` |`FB_DigitalInput_Config`| `` |  |
| `s_itfStatistics` |`ITF_BaseExt_Statistics`| `s_fbStatistics` | Statistics |
| `s_fbStatistics` |`FB_BaseExt_Statistics`| `` |  |
| `s_bStaInput` |`BOOL`| `` | Processed input value |
| `s_bStaInputFiltered` |`BOOL`| `` | Filtered input |
| `s_bStaInputRaw` |`BOOL`| `` | Raw value input (can be inverted), without filtering and delays |
| `s_bStaInputOsr` |`BOOL`| `` | One shot rising edge value input |
| `s_bStaInputOsf` |`BOOL`| `` | One shot falling edge value input |
| `s_bStaInputRawOsr` |`BOOL`| `` | One shot rising edge raw value input |
| `s_bStaInputRawOsf` |`BOOL`| `` | One shot falling edge raw value input |
| `s_bStaInputPrev` |`BOOL`| `` |  |
| `s_tonShiftTime` |`TP`| `` | Shiftondelay |
| `s_tmShiftDuration` |`TIME`| `` | Shift signal duration |
| `s_osrStaInputFilt` |`R_TRIG`| `` |  |
| `s_osfStaInputFilt` |`F_TRIG`| `` |  |
| `s_bStaSimulation_On` |`BOOL`| `` | Simulation |
| `s_bActSimulation_Value` |`BOOL`| `` | Value for testing |


## Methods

<details>
<summary><strong>_m_InitInterfaces</strong> → BOOL;</summary>

Module initialization, set config interface.

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_itfConfig` | `ITF_BaseExt_Config` | INPUT |  |
| `i_itfStatistics` | `ITF_BaseExt_Statistics` | INPUT |  |

#### Returns
**BOOL;**

</details>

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
<summary><strong>m_Simulation</strong></summary>

Method to turn the simulation on and set simulation value with i_bValue.
Returns TRUE if simulation is turned ON.

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bSimulate` | `BOOL` | INPUT |  |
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
<summary><strong>p_itfConfig</strong></summary>

```st
PROPERTY p_itfConfig
```

</details>

