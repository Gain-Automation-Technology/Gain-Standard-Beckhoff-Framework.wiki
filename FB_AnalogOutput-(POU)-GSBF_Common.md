
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/IO/AnalogOutput/FB_AnalogOutput.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/IO/AnalogOutput/FB_AnalogOutput.TcPOU)


# FB_AnalogOutput (FUNCTION_BLOCK)

## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [Outputs](#outputs)
- [InOuts](#inouts)
- [Properties](#properties)
- [Methods](#methods)

This functionblock writes an analog output
The Function scales engineering value to the raw output value according to the output configuration (ST_AnalogOutput_Config). 
It also gives the possibility to locally force the analog output.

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
| Method | Name | Type | Description |
| ------ | ---- | ---- | ----------- |
| `m_ForceOn` | `i_fValue` | `LREAL` |  |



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
