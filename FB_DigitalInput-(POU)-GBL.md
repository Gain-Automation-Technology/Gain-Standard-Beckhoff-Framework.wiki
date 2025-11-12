
<div style="margin-bottom: 12px;">
	<a href="GBL-library" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/IO/DigitalInput/FB_DigitalInput.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/IO/DigitalInput/FB_DigitalInput.TcPOU)

# FB_DigitalInput (FUNCTION_BLOCK)

## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Methods](#methods)
## Class Diagram

```mermaid
classDiagram
    class FB_DigitalInput {
        +m_Filter()
        +m_Main()
        +m_Simulation()
        +p_bStaValue
        +p_bStaValueOsf
        +p_bStaValueOsr
        +p_bStaValueRaw
        +p_bStaValueRawOsf
        +p_bStaValueRawOsr
        +p_itfConfig
        +p_sInstancePath : FB_Base
        +s_itfConfig : ITF_DigitalInput_Config
        +s_fbConfig : FB_DigitalInput_Config
        +s_itfStatistics : ITF_BaseExt_Statistics
        +s_fbStatistics : FB_BaseExt_Statistics
        +s_bStaInput : BOOL
        +s_bStaInputFiltered : BOOL
        +s_bStaInputRaw : BOOL
        +s_bStaInputOsr : BOOL
        +s_bStaInputOsf : BOOL
        +s_bStaInputRawOsr : BOOL
        +s_bStaInputRawOsf : BOOL
        +s_bStaInputPrevFiltered : BOOL
        +s_bStaInputPrevRaw : BOOL
        +s_tonShiftTime : TP
        +s_tmShiftDuration : TIME
        +s_bFirstCycle : BOOL
        +s_bStaSimulation_On : BOOL
        +s_bActSimulation_Value : BOOL
    }

    class FB_BaseExt {
    }

    FB_DigitalInput --|> FB_BaseExt : extends

    class ITF_DigitalInput {
        <<interface>>
    }

    FB_DigitalInput ..|> ITF_DigitalInput : implements
```


## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
|------|------|----------|---------------|-------------|
| m_Filter | Method |  | FB_DigitalInput | Filter the input value by shift, on-delay and off-delay times  Returns filtered value  NOTE: When the Shift time is set to, for example, 60s, then only the first osr and osf signal during the shift time is used.  The other osr and osf signals during the 60s are ignored! Loss of signals is possible! |
| m_Main | Method |  | FB_DigitalInput | Main method of the FB |
| m_Simulation | Method |  | FB_DigitalInput | Method to turn the simulation on and set simulation value with i_bValue. Returns TRUE if simulation is turned ON. |
| p_bStaValue | Property | BOOL | FB_DigitalInput | Filtered value input (can be inverted) |
| p_bStaValueOsf | Property | BOOL | FB_DigitalInput | Filtered value input (can be inverted) one shot falling edge value input |
| p_bStaValueOsr | Property | BOOL | FB_DigitalInput | Filtered value input (can be inverted) one shot rising edge value input |
| p_bStaValueRaw | Property | BOOL | FB_DigitalInput | Unfiltered value input (can be inverted) |
| p_bStaValueRawOsf | Property | BOOL | FB_DigitalInput | Unfiltered value input (can be inverted) one shot falling edge raw value input |
| p_bStaValueRawOsr | Property | BOOL | FB_DigitalInput | Unfiltered value input (can be inverted) one shot rising edge raw value input |
| [p_itfConfig](ITF_DigitalInput_Config-%28ITF%29-GBL) | Property | ITF_DigitalInput_Config | FB_DigitalInput | Gets the interface to the configuration |
| p_sInstancePath | Property | T_MaxString | [FB_Base](FB_Base-%28POU%29-GBL) |  |

## Relationships

### Inheritance/Extension

- Extends: [FB_BaseExt](FB_BaseExt-%28POU%29-GBL)




## Methods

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
