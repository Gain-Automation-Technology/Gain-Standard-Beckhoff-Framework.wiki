
<div style="margin-bottom: 12px;">
	<a href="GBL-library" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/IO/DigitalOutput/FB_DigitalOutput.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/IO/DigitalOutput/FB_DigitalOutput.TcPOU)

# FB_DigitalOutput (FUNCTION_BLOCK)

## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Methods](#methods)
## Class Diagram

```mermaid
classDiagram
    class FB_DigitalOutput {
        +m_ForceOff()
        +m_ForceOn()
        +m_Main()
        +p_bValue
        +p_itfConfig
        +p_sInstancePath : FB_Base
        +s_itfConfig : ITF_DigitalOutput_Config
        +s_fbConfig : FB_DigitalOutput_Config
        +s_itfStatistics : ITF_BaseExt_Statistics
        +s_fbStatistics : FB_BaseExt_Statistics
        +s_bStaForce_On : BOOL
        +s_bActForce_Value : BOOL
        +s_bReqOutput : BOOL
        +s_bFirstCycle : BOOL
    }

    class FB_BaseExt {
    }

    FB_DigitalOutput --|> FB_BaseExt : extends

    class ITF_DigitalOutput {
        <<interface>>
    }

    FB_DigitalOutput ..|> ITF_DigitalOutput : implements
```


## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
|------|------|----------|---------------|-------------|
| m_ForceOff | Method |  | FB_DigitalOutput | Turn force value off and reset the force value. Returns TRUE if forcing is not turned off. |
| m_ForceOn | Method |  | FB_DigitalOutput | Turn force value on and set the value with i_bValue. Returns TRUE if forcing is turned on. |
| m_Main | Method |  | FB_DigitalOutput | Main method of the FB |
| p_bValue | Property | BOOL | FB_DigitalOutput | Requested value for output (can be inverted) |
| [p_itfConfig](ITF_DigitalOutput_Config-%28ITF%29-GBL) | Property | ITF_DigitalOutput_Config | FB_DigitalOutput | Gets the interface to the configuration |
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

Turn force value on and set the value with i_bValue.
Returns TRUE if forcing is turned on.
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bValue` | `BOOL` | INPUT |  |
</details>
<details>
<summary><strong>m_Main</strong></summary>

Main method of the FB
</details>
