
<div style="margin-bottom: 12px;">
	<a href="GBL-library" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/IO/AnalogOutput/FB_AnalogOutput.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/IO/AnalogOutput/FB_AnalogOutput.TcPOU)

# FB_AnalogOutput (FUNCTION_BLOCK)

## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Methods](#methods)
## Class Diagram

```mermaid
classDiagram
    class FB_AnalogOutput {
        +m_ForceOff()
        +m_ForceOn()
        +m_Main()
        +p_fStaValueRaw
        +p_fValue
        +p_itfConfig
        +p_sInstancePath : FB_Base
        +s_itfConfig : ITF_AnalogOutput_config
        +s_fbConfig : FB_AnalogOutput_Config
        +s_itfStatistics : ITF_BaseExt_Statistics
        +s_fbStatistics : FB_BaseExt_Statistics
        +s_fValue : LREAL
        +s_fbScaleOutput : FB_Scale
        +s_bStaForce_On : BOOL
        +s_fActForce_Value : LREAL
    }

    class FB_BaseExt {
    }

    FB_AnalogOutput --|> FB_BaseExt : extends

    class ITF_AnalogOutput {
        <<interface>>
    }

    FB_AnalogOutput ..|> ITF_AnalogOutput : implements
```


## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
|------|------|----------|---------------|-------------|
| m_ForceOff | Method |  | FB_AnalogOutput | Turn force value off and reset the force value. Returns TRUE if forcing is not turned off. |
| m_ForceOn | Method |  | FB_AnalogOutput | Turn force value on and set the value with i_fValue. Returns TRUE if forcing is turned on. |
| m_Main | Method |  | FB_AnalogOutput | Main method of the FB |
| p_fStaValueRaw | Property | LREAL | FB_AnalogOutput | Raw value of analogue output |
| p_fValue | Property | LREAL | FB_AnalogOutput | Output data value in engineering units |
| p_itfConfig | Property | ITF_AnalogOutput_Config | FB_AnalogOutput | Gets the interface to the configuration |
| p_sInstancePath | Property | T_MaxString | [FB_Base](FB_Base-%28POU%29-GBL) |  |

## Relationships

### Inheritance/Extension

- Extends: [FB_BaseExt](FB_BaseExt-%28POU%29-GBL)




## Methods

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
