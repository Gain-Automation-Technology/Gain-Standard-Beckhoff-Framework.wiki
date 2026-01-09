
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/IO/AnalogOutput/FB_AnalogOutput.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/IO/AnalogOutput/FB_AnalogOutput.TcPOU)


# FB_AnalogOutput (FUNCTION_BLOCK)




## Contents

- [Class Diagram](#class-diagram)
- [Properties](#properties)
- [Methods](#methods)

This functionblock writes an analog output<br>The Function scales engineering value to the raw output value according to the output configuration (ST_AnalogOutput_Config). <br>It also gives the possibility to locally force the analog output.

## Class Diagram
```mermaid
classDiagram
    class FB_AnalogOutput {
        +p_fStaValueRaw : LREAL
        +p_fValue : LREAL
        +p_itfConfig : ITF_AnalogOutput_Config
        +p_sInstancePath : T_MaxString [FB_Base]
        +m_ForceOff()
        +m_ForceOn()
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










## Properties
| Name | Type | Inherited From | Description |
| ---- | ---- | ---------- | ----------- |
| `p_fStaValueRaw` | `LREAL` |  | Raw value of analogue output |
| `p_fValue` | `LREAL` |  | Output data value in engineering units |
| `p_itfConfig` | `ITF_AnalogOutput_Config` |  | Gets the interface to the configuration |
| `p_sInstancePath` | `T_MaxString` | FB_Base |  |

## Methods
<details>
<summary><strong>m_ForceOff</strong></summary>

Turn force value off and reset the force value.<br>Returns TRUE if forcing is not turned off.
</details>
<details>
<summary><strong>m_ForceOn</strong></summary>

Turn force value on and set the value with i_fValue.<br>Returns TRUE if forcing is turned on.
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_fValue` | `LREAL` | INPUT |  |
</details>
<details>
<summary><strong>m_Main</strong></summary>

Main method of the FB
</details>
