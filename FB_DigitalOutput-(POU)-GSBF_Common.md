
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/IO/DigitalOutput/FB_DigitalOutput.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/IO/DigitalOutput/FB_DigitalOutput.TcPOU)


# FB_DigitalOutput (FUNCTION_BLOCK)

## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [Outputs](#outputs)
- [InOuts](#inouts)
- [Properties](#properties)
- [Methods](#methods)

This functionblock writes the digital output to the hardware
The Function can invert the digital output according to the configuration (ST_DigitalOutput_Config). 
It also gives the possibility to locally force the digital output.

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
| Method | Name | Type | Description |
| ------ | ---- | ---- | ----------- |
| `m_ForceOn` | `i_bValue` | `BOOL` |  |



## Properties
| Name | Type | DataType | Description |
| ---- | ---- | ---------- | ----------- |
| `p_bValue` | `BOOL` | FB_DigitalOutput | Requested value for output (can be inverted) |
| `p_itfConfig` | `ITF_DigitalOutput_Config` | FB_DigitalOutput | Gets the interface to the configuration |
| `p_sInstancePath` | `T_MaxString` | FB_Base |  |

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
