[Home](Home) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/IO/DigitalOutput/FB_DigitalOutput.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/v1.5.0.0/GSBF_Common/POUs/5_Auxiliary/IO/DigitalOutput/FB_DigitalOutput.TcPOU)


# FB_DigitalOutput (FUNCTION_BLOCK)



## Contents

- [Class Diagram](#class-diagram)
- [Properties](#properties)
- [Methods](#methods)

This functionblock writes the digital output to the hardware<br><br>The Function can invert the digital output according to the configuration (ST_DigitalOutput_Config). <br>It also gives the possibility to locally force the digital output.

## Class Diagram
```mermaid
classDiagram
    class FB_DigitalOutput {
        +p_bValue : BOOL
        +p_itfConfig : ITF_DigitalOutput_Config
        +p_sInstancePath : T_MaxString [FB_Base]
        +m_Force() : BOOL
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
| `p_sInstancePath` | `T_MaxString` | FB_Base | Instance path of this FB. |

## Methods
<details>
<summary><strong>m_Force</strong> → BOOL</summary>

Method to turn the forcing on and set force value with i_bValue, overrules simulation mode.<br>Returns TRUE if forcing is turned ON.
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bForce` | `BOOL` | INPUT | Set in force mode |
| `i_bValue` | `BOOL` | INPUT | force value |
#### Returns
**BOOL**
</details>
<details>
<summary><strong>m_Main</strong></summary>

Main method of the FB
</details>
