
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/IO/AnalogOutput/FB_AnalogOutput.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/IO/AnalogOutput/FB_AnalogOutput.TcPOU)


# FB_AnalogOutput (FUNCTION_BLOCK)




## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [Properties](#properties)
- [Methods](#methods)

This functionblock writes an analog output
The Function scales engineering value to the raw output value according to the output configuration (ST_AnalogOutput_Config). 
It also gives the possibility to locally force the analog output.

## Class Diagram
```mermaid
classDiagram
    class FB_AnalogOutput {
        +i_bReqEnableHmiControls : BOOL [FB_BaseExt]
        +p_fStaValueRaw : LREAL
        +p_fValue : LREAL
        +p_itfConfig : ITF_AnalogOutput_Config
        +p_bEnableHmiControls : BOOL [FB_BaseExt]
        +p_sInstancePath : T_MaxString [FB_Base]
        +m_Force()
        +m_Main()
    }

    class FB_BaseExt {
    }

    FB_AnalogOutput --|> FB_BaseExt : extends

    class ITF_AnalogOutput {
        <<interface>>
    }

    FB_AnalogOutput ..|> ITF_AnalogOutput : implements
```

## Inputs
| Name | Type | Inherited From | Description |
| ---- | ---- | -------------- | ----------- |
| `i_bReqEnableHmiControls` | `BOOL` | FB_BaseExt | Allow manual control from HMI block |









## Properties
| Name | Type | Inherited From | Description |
| ---- | ---- | ---------- | ----------- |
| `p_fStaValueRaw` | `LREAL` |  | Raw value of analogue output |
| `p_fValue` | `LREAL` |  | Output data value in engineering units |
| `p_itfConfig` | `ITF_AnalogOutput_Config` |  | Gets the interface to the configuration |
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
| `i_fValue` | `LREAL` | INPUT | force value |
</details>
<details>
<summary><strong>m_Main</strong></summary>

Main method of the FB
</details>
