
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/IO/DigitalOutput/FB_DigitalOutput.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/IO/DigitalOutput/FB_DigitalOutput.TcPOU)


# FB_DigitalOutput (FUNCTION_BLOCK)




## Contents

- [Class Diagram](#class-diagram)
- [Properties](#properties)
- [Methods](#methods)

This functionblock writes the digital output to the hardware<br>The Function can invert the digital output according to the configuration (ST_DigitalOutput_Config). <br>It also gives the possibility to locally force the digital output.

## Class Diagram
```mermaid
classDiagram
    class FB_DigitalOutput {
        +p_bValue : BOOL
        +p_itfConfig : ITF_DigitalOutput_Config
        +p_sInstancePath : T_MaxString [FB_Base]
        +m_ForceOff()
        +m_ForceOn()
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










## Properties
| Name | Type | Inherited From | Description |
| ---- | ---- | ---------- | ----------- |
| `p_bValue` | `BOOL` |  | Requested value for output (can be inverted) |
| `p_itfConfig` | `ITF_DigitalOutput_Config` |  | Gets the interface to the configuration |
| `p_sInstancePath` | `T_MaxString` | FB_Base |  |

## Methods
<details>
<summary><strong>m_ForceOff</strong></summary>

Turn force value off and reset the force value.<br>Returns TRUE if forcing is not turned off.
</details>
<details>
<summary><strong>m_ForceOn</strong></summary>

Turn force value on and set the value with i_bValue.<br>Returns TRUE if forcing is turned on.
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bValue` | `BOOL` | INPUT |  |
</details>
<details>
<summary><strong>m_Main</strong></summary>

Main method of the FB
</details>
