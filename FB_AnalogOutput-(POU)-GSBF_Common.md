
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/IO/AnalogOutput/FB_AnalogOutput.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/IO/AnalogOutput/FB_AnalogOutput.TcPOU)

# FB_AnalogOutput (FUNCTION_BLOCK)

## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Locals](#locals)- [Methods](#methods)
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
| p_sInstancePath | Property | T_MaxString | [FB_Base](FB_Base-%28POU%29-GSBF_Common) |  |

## Relationships

### Inheritance/Extension

- Extends: [FB_BaseExt](FB_BaseExt-%28POU%29-GSBF_Common)



## Locals

| Name | Type | Description |
| ---- | ---- | ----------- |
| `s_itfConfig` | [ITF_AnalogOutput_config](ITF_AnalogOutput_config-%28ITF%29-GSBF_Common) | Configuration struct as an interface |
| `s_fbConfig` | [FB_AnalogOutput_Config](FB_AnalogOutput_Config-%28POU%29-GSBF_Common) |  |
| `s_itfStatistics` | [ITF_BaseExt_Statistics](ITF_BaseExt_Statistics-%28ITF%29-GSBF_Common) | Statistics |
| `s_fbStatistics` | [FB_BaseExt_Statistics](FB_BaseExt_Statistics-%28POU%29-GSBF_Common) |  |
| `s_fValue` | `LREAL` | Output data value in engineering units |
| `s_fbScaleOutput` | [FB_Scale](FB_Scale-%28POU%29-GSBF_Common) | FB for scaling Output |
| `s_bStaForce_On` | `BOOL` | Forcing |
| `s_fActForce_Value` | `LREAL` |  |


## Properties

| Name | Type | DataType | Description |
| ---- | ---- | ---------- | ----------- |
| `p_fStaValueRaw` | `LREAL` | FB_AnalogOutput | Raw value of analogue output |
| `p_fValue` | `LREAL` | FB_AnalogOutput | Output data value in engineering units |
| `p_itfConfig` | `ITF_AnalogOutput_Config` | FB_AnalogOutput | Gets the interface to the configuration |
| `p_sInstancePath` | `T_MaxString` | FB_Base |  |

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
