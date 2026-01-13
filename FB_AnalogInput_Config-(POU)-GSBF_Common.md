
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/IO/AnalogInput/_Config/FB_AnalogInput_Config.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/IO/AnalogInput/_Config/FB_AnalogInput_Config.TcPOU)


# FB_AnalogInput_Config (FUNCTION_BLOCK)




## Contents

- [Class Diagram](#class-diagram)
- [Properties](#properties)
- [Methods](#methods)


## Class Diagram
```mermaid
classDiagram
    class FB_AnalogInput_Config {
        +p_tmFilterTime : TIME
        +p_bLimitValToMinMax : Bool [FB_Analog_Config]
        +p_fInMax : LReal [FB_Analog_Config]
        +p_fInMin : LReal [FB_Analog_Config]
        +p_fOutMax : LReal [FB_Analog_Config]
        +p_fOutMin : LReal [FB_Analog_Config]
        +p_sInstancePath : T_MaxString [FB_Base]
        +m_Main() [FB_Base]
    }

    class FB_Analog_Config {
    }

    FB_AnalogInput_Config --|> FB_Analog_Config : extends

    class ITF_AnalogInput_Config {
        <<interface>>
    }

    FB_AnalogInput_Config ..|> ITF_AnalogInput_Config : implements
```












## Properties
| Name | Type | Inherited From | Description |
| ---- | ---- | ---------- | ----------- |
| `p_tmFilterTime` | `TIME` |  | Get/Set configuration |
| `p_bLimitValToMinMax` | `Bool` | FB_Analog_Config | Get/Set configuration |
| `p_fInMax` | `LReal` | FB_Analog_Config | Get/Set configuration |
| `p_fInMin` | `LReal` | FB_Analog_Config | Get/Set configuration |
| `p_fOutMax` | `LReal` | FB_Analog_Config | Get/Set configuration |
| `p_fOutMin` | `LReal` | FB_Analog_Config | Get/Set configuration |
| `p_sInstancePath` | `T_MaxString` | FB_Base | Instance path of this FB. |

## Methods
<details>
<summary><strong>m_Main <em>(inherited from <a href="FB_Base-%28POU%29-GSBF_Common">FB_Base</a>)</em></strong></summary>

Main method of the FB
</details>
