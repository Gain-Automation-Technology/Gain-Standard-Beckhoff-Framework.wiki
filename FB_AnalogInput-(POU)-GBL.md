# FB_AnalogInput (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/IO/AnalogInput/FB_AnalogInput.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/IO/AnalogInput/FB_AnalogInput.TcPOU)

## Contents

- [Class Diagram](#class-diagram)
- [Locals](#locals)
- [Methods](#methods)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class FB_AnalogInput {
        +m_Filter() LREAL // Filtered value used at q_fStaValue and p_fStaValue
        +m_Main()
        +m_Simulation() BOOL
        +m_AddHmi(): BOOL
        +p_bStaError
        +p_bStaOverrange
        +p_bStaUnderrange
    }

    class FB_BaseExt {
    }

    FB_AnalogInput --|> FB_BaseExt : extends

    class ITF_AnalogInput {
        <<interface>>
    }

    FB_AnalogInput ..|> ITF_AnalogInput : implements
```

## Relationships

### Inheritance/Extension

- Extends: [FB_BaseExt](FB_BaseExt-%28POU%29-GBL)
### Interfaces/Implements

- Implements: `ITF_AnalogInput`

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_itfConfig` |`ITF_AnalogInput_Config`| `s_fbConfig` | Configuration struct as an interface |
| `s_fbConfig` |`FB_AnalogInput_Config`| `` |  |
| `s_itfStatistics` |`ITF_BaseExt_Statistics`| `s_fbStatistics` | Statistics |
| `s_fbStatistics` |`FB_BaseExt_Statistics`| `` |  |
| `s_fStaValue` |`LREAL`| `` | Scaled and filtered value of analogue input |
| `s_fStaValueRaw` |`LREAL`| `` | Raw value of analogue input |
| `s_bStaOverrange` |`BOOL`| `` | Input value at overrange |
| `s_bStaUnderrange` |`BOOL`| `` | Input value at underrange |
| `s_bStaError` |`BOOL`| `` | Input value has an error |
| `s_fbScaleInput` |`FB_Scale`| `` | FB for scaling input |
| `s_fStaValueScaled` |`LREAL`| `` | Scaled value |
| `s_fStaValueFiltered` |`LREAL`| `` | Filtered (and scaled) value |
| `s_bStaSimulation_On` |`BOOL`| `` | Simulation |
| `s_fActSimulation_Value` |`LREAL`| `` | value for testing |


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
<summary><strong>m_Simulation</strong> → BOOL</summary>

Method to turn the simulation on and set simulation value with i_fValue.

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bSimulate` | `BOOL` | INPUT |  |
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
<summary><strong>p_itfConfig</strong></summary>

```st
PROPERTY p_itfConfig
```

</details>

