
<div style="margin-bottom: 12px;">
	<a href="GBL-library" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/IO/AnalogInput/FB_AnalogInput.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/IO/AnalogInput/FB_AnalogInput.TcPOU)

# FB_AnalogInput (FUNCTION_BLOCK)

## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Methods](#methods)
## Class Diagram

```mermaid
classDiagram
    class FB_AnalogInput {
        +m_Filter()
        +m_Main()
        +m_Simulation()
        +p_bStaError
        +p_bStaOverrange
        +p_bStaUnderrange
        +p_fStaValue
        +p_fStaValueRaw
        +p_itfConfig
        +p_sInstancePath : FB_Base
        +s_itfConfig : ITF_AnalogInput_Config
        +s_fbConfig : FB_AnalogInput_Config
        +s_itfStatistics : ITF_BaseExt_Statistics
        +s_fbStatistics : FB_BaseExt_Statistics
        +s_fStaValue : LREAL
        +s_fStaValueRaw : LREAL
        +s_bStaOverrange : BOOL
        +s_bStaUnderrange : BOOL
        +s_bStaError : BOOL
        +s_fbScaleInput : FB_Scale
        +s_fStaValueScaled : LREAL
        +s_fStaValueFiltered : LREAL
        +s_bStaSimulation_On : BOOL
        +s_fActSimulation_Value : LREAL
    }

    class FB_BaseExt {
    }

    FB_AnalogInput --|> FB_BaseExt : extends

    class ITF_AnalogInput {
        <<interface>>
    }

    FB_AnalogInput ..|> ITF_AnalogInput : implements
```


## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
|------|------|----------|---------------|-------------|
| m_Filter | Method | LREAL // Filtered value used at q_fStaValue and p_fStaValue | FB_AnalogInput | Filter the scaled value by as filtertime |
| m_Main | Method |  | FB_AnalogInput | Main method of the FB |
| m_Simulation | Method | BOOL | FB_AnalogInput | Method to turn the simulation on and set simulation value with i_fValue. |
| p_bStaError | Property | BOOL | FB_AnalogInput | Analogue input error status from hardware |
| p_bStaOverrange | Property | BOOL | FB_AnalogInput | Status overrange analogue input |
| p_bStaUnderrange | Property | BOOL | FB_AnalogInput | Status underrange analogue input |
| p_fStaValue | Property | LREAL | FB_AnalogInput | Scaled  value of analogue input in engineering units |
| p_fStaValueRaw | Property | LREAL | FB_AnalogInput | Raw value of analogue input |
| [p_itfConfig](ITF_AnalogInput_Config-%28ITF%29-GBL) | Property | ITF_AnalogInput_Config | FB_AnalogInput | Gets the interface to the configuration |
| p_sInstancePath | Property | T_MaxString | [FB_Base](FB_Base-%28POU%29-GBL) |  |

## Relationships

### Inheritance/Extension

- Extends: [FB_BaseExt](FB_BaseExt-%28POU%29-GBL)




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
