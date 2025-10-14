# FB_AnalogInput (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/IO/AnalogInput/FB_AnalogInput.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/IO/AnalogInput/FB_AnalogInput.TcPOU)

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
    class FB_AnalogInput {
        +i_stConfig: ST_AnalogInput_Config
        +q_fStaValue: LREAL
        +q_fStaValueRaw: LREAL
        +q_bStaOverrange: BOOL
        +q_bStaUnderrange: BOOL
        +q_bStaError: BOOL
        +m_Filter() LREAL // Filtered value used at q_fStaValue and p_fStaValue
        +m_Main()
        +m_SimulationOff() BOOL
        +m_SimulationOn() BOOL
        +m_AddHmi(): BOOL
        +p_bStaError
        +p_bStaOverrange
        +p_bStaUnderrange
    }

    class FB_Base {
    }

    FB_AnalogInput --|> FB_Base : extends

    class ITF_IO_AnalogInput {
        <<interface>>
    }

    FB_AnalogInput ..|> ITF_IO_AnalogInput : implements
```

## Relationships

### Inheritance/Extension

- Extends: [FB_Base](FB_Base-%28POU%29-GBL)
### Interfaces/Implements

- Implements: `ITF_IO_AnalogInput`

## Related Components

This POU uses the following components:- `FB_Scale`- `ST_AnalogInput_Config`

## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_stConfig` |[ST_AnalogInput_Config](ST_AnalogInput_Config-%28DUT%29-GBL)| `` | Config Interface |

## Outputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `q_fStaValue` |`LREAL`| `` | Scaled and filtered value of analogue input |
| `q_fStaValueRaw` |`LREAL`| `` | Raw value of analogue input |
| `q_bStaOverrange` |`BOOL`| `` | Input value at overrange |
| `q_bStaUnderrange` |`BOOL`| `` | Input value at underrange |
| `q_bStaError` |`BOOL`| `` | Input value has an error |

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_fbScaleInput` |`FB_Scale`| `` | FB for scaling input |
| `s_fStaValueScaled` |`LREAL`| `` | Scaled value |
| `s_fStaValueFiltered` |`LREAL`| `` | Filtered (and scaled) value |
| `s_bStaSimulation_On` |`BOOL`| `` | Simulation |
| `s_fActSimulation_Value` |`LREAL`| `` | value for testing |


## Methods

<details>
<summary><strong>m_Filter</strong> → LREAL // Filtered value used at q_fStaValue and p_fStaValue</summary>

Filter the scaled value by as filtertime

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_fValue` | `LREAL` | INPUT |  |

#### Returns
**LREAL // Filtered value used at q_fStaValue and p_fStaValue**

</details>

<details>
<summary><strong>m_Main</strong></summary>

Main method of the FB

</details>

<details>
<summary><strong>m_SimulationOff</strong> → BOOL</summary>

Method to turn the simulation off and reset simulation value.

#### Returns
**BOOL**

</details>

<details>
<summary><strong>m_SimulationOn</strong> → BOOL</summary>

Method to turn the simulation on and set simulation value with i_fValue.

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_fValue` | `LREAL` | INPUT |  |

#### Returns
**BOOL**

</details>

## Properties

<details>
<summary><strong>p_bStaError</strong></summary>

```st
PROPERTY p_bStaError
```

</details>

<details>
<summary><strong>p_bStaOverrange</strong></summary>

```st
PROPERTY p_bStaOverrange
```

</details>

<details>
<summary><strong>p_bStaUnderrange</strong></summary>

```st
PROPERTY p_bStaUnderrange
```

</details>

<details>
<summary><strong>p_fStaValue</strong></summary>

```st
PROPERTY p_fStaValue
```

</details>

<details>
<summary><strong>p_fStaValueRaw</strong></summary>

```st
PROPERTY p_fStaValueRaw
```

</details>

<details>
<summary><strong>p_rstConfig</strong></summary>

```st
PROPERTY p_rstConfig
```

</details>

