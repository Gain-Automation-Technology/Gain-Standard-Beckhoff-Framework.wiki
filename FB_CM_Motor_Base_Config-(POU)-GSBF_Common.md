
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/4_Control_Modules/Motor/CM_Motor_Base/_Config/FB_CM_Motor_Base_Config.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Motor/CM_Motor_Base/_Config/FB_CM_Motor_Base_Config.TcPOU)


# FB_CM_Motor_Base_Config (FUNCTION_BLOCK)




## Contents

- [Class Diagram](#class-diagram)
- [Properties](#properties)
- [Methods](#methods)


## Class Diagram
```mermaid
classDiagram
    class FB_CM_Motor_Base_Config {
        +p_bCfgEnableReverse : BOOL
        +p_tmCfgOutputStartDelay : TIME
        +p_tmCfgReversingDelay : TIME
        +p_tmCfgStartDelay : TIME
        +p_stCfgEventEntry : TcEventEntry [FB_CM_Base_Config]
        +p_sInstancePath : T_MaxString [FB_Base]
        +m_Main() [FB_Base]
    }

    class FB_CM_Base_Config {
    }

    FB_CM_Motor_Base_Config --|> FB_CM_Base_Config : extends

    class ITF_CM_Motor_Base_Config {
        <<interface>>
    }

    FB_CM_Motor_Base_Config ..|> ITF_CM_Motor_Base_Config : implements
```












## Properties
| Name | Type | Inherited From | Description |
| ---- | ---- | ---------- | ----------- |
| `p_bCfgEnableReverse` | `BOOL` |  | Get/Set configuration |
| `p_tmCfgOutputStartDelay` | `TIME` |  | Get/Set configuration |
| `p_tmCfgReversingDelay` | `TIME` |  | Get/Set configuration |
| `p_tmCfgStartDelay` | `TIME` |  | Get/Set configuration |
| `p_stCfgEventEntry` | `TcEventEntry` | FB_CM_Base_Config | Optional. Event entry |
| `p_sInstancePath` | `T_MaxString` | FB_Base | Instance path of this FB. |

## Methods
<details>
<summary><strong>m_Main <em>(inherited from <a href="FB_Base-%28POU%29-GSBF_Common">FB_Base</a>)</em></strong></summary>

Main method of the FB
</details>
