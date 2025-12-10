
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/IO/DigitalOutput/FB_DigitalOutput.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/IO/DigitalOutput/FB_DigitalOutput.TcPOU)


# FB_DigitalOutput (FUNCTION_BLOCK)




## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [Properties](#properties)
- [Methods](#methods)

This functionblock writes the digital output to the hardware
The Function can invert the digital output according to the configuration (ST_DigitalOutput_Config). 
It also gives the possibility to locally force the digital output.

## Class Diagram
```mermaid
classDiagram
    class FB_DigitalOutput {
        +i_bReqEnableHmiControls : BOOL [FB_BaseExt]
        +p_bValue : BOOL
        +p_itfConfig : ITF_DigitalOutput_Config
        +p_bEnableHmiControls : BOOL [FB_BaseExt]
        +p_sInstancePath : T_MaxString [FB_Base]
        +m_Force()
        +m_Main()
    }

    class FB_BaseExt {
    }

    FB_DigitalOutput --|> FB_BaseExt : extends

    class ITF_DigitalOutput {
        <<interface>>
    }

    FB_DigitalOutput ..|> ITF_DigitalOutput : implements
```

## Inputs
| Name | Type | Inherited From | Description |
| ---- | ---- | -------------- | ----------- |
| `i_bReqEnableHmiControls` | `BOOL` | FB_BaseExt | Allow manual control from HMI block |









## Properties
| Name | Type | Inherited From | Description |
| ---- | ---- | ---------- | ----------- |
| `p_bValue` | `BOOL` |  | Requested value for output (can be inverted) |
| `p_itfConfig` | `ITF_DigitalOutput_Config` |  | Gets the interface to the configuration |
| `p_bEnableHmiControls` | `BOOL` | FB_BaseExt |  |
| `p_sInstancePath` | `T_MaxString` | FB_Base |  |

## Methods
<details>
<summary><strong>m_Force</strong></summary>

Method to turn the forcing on and set force value with i_bValue, overrules simulation mode.
Returns TRUE if forcing is turned ON.
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bForce` | `BOOL` | INPUT | Set in force mode |
| `i_bValue` | `BOOL` | INPUT | force value |
</details>
<details>
<summary><strong>m_Main</strong></summary>

Main method of the FB
</details>
