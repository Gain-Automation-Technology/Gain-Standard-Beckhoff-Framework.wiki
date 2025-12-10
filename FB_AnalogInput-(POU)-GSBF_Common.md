
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/IO/AnalogInput/FB_AnalogInput.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/IO/AnalogInput/FB_AnalogInput.TcPOU)


# FB_AnalogInput (FUNCTION_BLOCK)




## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [Properties](#properties)
- [Methods](#methods)

This functionblock reads in the analog input from the hardware
The Function scales the raw input value to a engineering value according to the input configuration (ST_AnalogInput_Config). 
It can also apply a preconfigured filter time to the output value of the function.
Also, a over and underrange detection is sent to the output. 
Locally, simulation value can be set to overwrite the hardware value

## Class Diagram
```mermaid
classDiagram
    class FB_AnalogInput {
        +i_bReqEnableHmiControls : BOOL [FB_BaseExt]
        +p_bStaError : BOOL
        +p_bStaOverrange : BOOL
        +p_bStaUnderrange : BOOL
        +p_fStaValue : LREAL
        +p_fStaValueRaw : LREAL
        +p_itfConfig : ITF_AnalogInput_Config
        +p_bEnableHmiControls : BOOL [FB_BaseExt]
        +p_sInstancePath : T_MaxString [FB_Base]
        +m_Filter() : LREAL // Filtered value used at q_fStaValue and p_fStaValue
        +m_Force()
        +m_Main()
        +m_Simulation() : BOOL
    }

    class FB_BaseExt {
    }

    FB_AnalogInput --|> FB_BaseExt : extends

    class ITF_AnalogInput {
        <<interface>>
    }

    FB_AnalogInput ..|> ITF_AnalogInput : implements
```

## Inputs
| Name | Type | Inherited From | Description |
| ---- | ---- | -------------- | ----------- |
| `i_bReqEnableHmiControls` | `BOOL` | FB_BaseExt | Allow manual control from HMI block |









## Properties
| Name | Type | Inherited From | Description |
| ---- | ---- | ---------- | ----------- |
| `p_bStaError` | `BOOL` |  | Analogue input error status from hardware |
| `p_bStaOverrange` | `BOOL` |  | Status overrange analogue input |
| `p_bStaUnderrange` | `BOOL` |  | Status underrange analogue input |
| `p_fStaValue` | `LREAL` |  | Scaled  value of analogue input in engineering units |
| `p_fStaValueRaw` | `LREAL` |  | Raw value of analogue input |
| `p_itfConfig` | `ITF_AnalogInput_Config` |  | Gets the interface to the configuration |
| `p_bEnableHmiControls` | `BOOL` | FB_BaseExt |  |
| `p_sInstancePath` | `T_MaxString` | FB_Base |  |

## Methods
<details>
<summary><strong>m_Filter</strong> → LREAL // Filtered value used at q_fStaValue and p_fStaValue</summary>

Filter the scaled value by as filtertime
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_fValue` | `LREAL` | INPUT | Scaled value |
#### Returns
**LREAL // Filtered value used at q_fStaValue and p_fStaValue**
</details>
<details>
<summary><strong>m_Force</strong></summary>

Method to turn the forcing on and set force value with i_bValue, overrules simulation mode.
Returns TRUE if forcing is turned ON.
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bForce` | `BOOL` | INPUT | Set in force mode |
| `i_fValue` | `LREAL` | INPUT | force value |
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
| `i_bSimulate` | `BOOL` | INPUT | Set in simulation mode |
| `i_fValue` | `LREAL` | INPUT | Simulation value |
#### Returns
**BOOL**
</details>
