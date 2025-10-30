
<div style="margin-bottom: 12px;">
	<a href="GBL-library" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

# FB_AnalogInput (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/IO/AnalogInput/FB_AnalogInput.TcPOU](GBL/POUs/5_Auxiliary/IO/AnalogInput/FB_AnalogInput.TcPOU)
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
| p_bStaError | Property |  | FB_AnalogInput |  |
| p_bStaOverrange | Property |  | FB_AnalogInput |  |
| p_bStaUnderrange | Property |  | FB_AnalogInput |  |
| p_fStaValue | Property |  | FB_AnalogInput |  |
| p_fStaValueRaw | Property |  | FB_AnalogInput |  |
| p_itfConfig | Property |  | FB_AnalogInput |  |
| p_sInstancePath | Property | = &#39;call&#39;} | FB_Base |  |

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
