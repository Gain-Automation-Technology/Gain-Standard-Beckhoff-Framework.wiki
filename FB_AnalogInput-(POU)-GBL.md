

<div style="display: flex; gap: 12px; margin-bottom: 18px; flex-wrap: wrap;">
	<a href="GBL-library" style="background: #667eea; color: white; padding: 8px 18px; border-radius: 6px; text-decoration: none; font-weight: bold;">⬅️ Back to GBL Library</a>
	<a href="POUs-GBL.md" style="background: #764ba2; color: white; padding: 8px 18px; border-radius: 6px; text-decoration: none; font-weight: bold;">POUs (GBL)</a>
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

| Inherited from | Name | Type | Description |
|---------------|------|------|-------------|
| FB_AnalogInput | m_Filter | Method | Filter the scaled value by as filtertime |
| FB_AnalogInput | m_Main | Method | Main method of the FB |
| FB_AnalogInput | m_Simulation | Method | Method to turn the simulation on and set simulation value with i_fValue. |
| FB_AnalogInput | p_bStaError | Property |  |
| FB_AnalogInput | p_bStaOverrange | Property |  |
| FB_AnalogInput | p_bStaUnderrange | Property |  |
| FB_AnalogInput | p_fStaValue | Property |  |
| FB_AnalogInput | p_fStaValueRaw | Property |  |
| FB_AnalogInput | p_itfConfig | Property |  |
| FB_Base | p_sInstancePath | Property |  |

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
