# FB_AnalogOutput (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/IO/AnalogOutput/FB_AnalogOutput.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/IO/AnalogOutput/FB_AnalogOutput.TcPOU)

## Contents

- [Class Diagram](#class-diagram)
- [Locals](#locals)
- [Methods](#methods)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class FB_AnalogOutput {
        +m_ForceOff()
        +m_ForceOn()
        +m_Main()
        +m_AddHmi(): BOOL
        +p_fStaValueRaw
        +p_fValue
        +p_itfConfig
    }

    class FB_BaseExt {
    }

    FB_AnalogOutput --|> FB_BaseExt : extends

    class ITF_AnalogOutput {
        <<interface>>
    }

    FB_AnalogOutput ..|> ITF_AnalogOutput : implements
```

## Relationships

### Inheritance/Extension

- Extends: [FB_BaseExt](FB_BaseExt-%28POU%29-GBL)
### Interfaces/Implements

- Implements: `ITF_AnalogOutput`

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_itfConfig` |`ITF_AnalogOutput_config`| `s_fbConfig` | Configuration struct as an interface |
| `s_fbConfig` |`FB_AnalogOutput_Config`| `` |  |
| `s_itfStatistics` |`ITF_BaseExt_Statistics`| `s_fbStatistics` | Statistics |
| `s_fbStatistics` |`FB_BaseExt_Statistics`| `` |  |
| `s_fValue` |`LREAL`| `` | Output data value in engineering units |
| `s_fbScaleOutput` |`FB_Scale`| `` | FB for scaling Output |
| `s_bStaForce_On` |`BOOL`| `` | Forcing |
| `s_fActForce_Value` |`LREAL`| `` |  |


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
<summary><strong>m_ForceOff</strong></summary>

Turn force value off and reset the force value.
Returns TRUE if forcing is not turned off.

</details>

<details>
<summary><strong>m_ForceOn</strong></summary>

Turn force value on and set the value with i_fValue.
Returns TRUE if forcing is turned on.

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_fValue` | `LREAL` | INPUT |  |

</details>

<details>
<summary><strong>m_Main</strong></summary>

Main method of the FB

</details>

## Properties

<details>
<summary><strong>p_fStaValueRaw</strong></summary>

```st
PROPERTY p_fStaValueRaw
```

</details>

<details>
<summary><strong>p_fValue</strong></summary>

```st
PROPERTY p_fValue
```

</details>

<details>
<summary><strong>p_itfConfig</strong></summary>

```st
PROPERTY p_itfConfig
```

</details>

