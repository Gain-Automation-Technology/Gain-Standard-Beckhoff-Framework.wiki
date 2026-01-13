
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/4_Control_Modules/Valve/CM_Valve/_Config/FB_CM_Valve_Config.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Valve/CM_Valve/_Config/FB_CM_Valve_Config.TcPOU)


# FB_CM_Valve_Config (FUNCTION_BLOCK)




## Contents

- [Class Diagram](#class-diagram)
- [Properties](#properties)
- [Methods](#methods)


## Class Diagram
```mermaid
classDiagram
    class FB_CM_Valve_Config {
        +p_itfCfgAlmFeedbackBothOn : ITF_AlarmHandler_Config
        +p_itfCfgAlmFeedbackOff : ITF_AlarmHandler_Config
        +p_itfCfgAlmFeedbackOn : ITF_AlarmHandler_Config
        +p_ItfFeedbackOff : ITF_DigitalInput_Config
        +p_ItfFeedbackOn : ITF_DigitalInput_Config
        +p_itfVvOff : ITF_DigitalOutput_Config
        +p_itfVvOn : ITF_DigitalOutput_Config
        +p_bCfgBiStable : BOOL [FB_CM_Valve_Base_Config]
        +p_bCfgStateOnError : E_CM_Valve_Base_StateOnError_Type [FB_CM_Valve_Base_Config]
        +p_tmCfgBiStableDelay : TIME [FB_CM_Valve_Base_Config]
        +p_stCfgEventEntry : TcEventEntry [FB_CM_Base_Config]
        +p_sInstancePath : T_MaxString [FB_Base]
        +m_Main() [FB_Base]
    }

    class FB_CM_Valve_Base_Config {
    }

    FB_CM_Valve_Config --|> FB_CM_Valve_Base_Config : extends

    class ITF_CM_Valve_Config {
        <<interface>>
    }

    FB_CM_Valve_Config ..|> ITF_CM_Valve_Config : implements
```












## Properties
| Name | Type | Inherited From | Description |
| ---- | ---- | ---------- | ----------- |
| `p_itfCfgAlmFeedbackBothOn` | `ITF_AlarmHandler_Config` |  | Get/Set configuration |
| `p_itfCfgAlmFeedbackOff` | `ITF_AlarmHandler_Config` |  | Get/Set configuration |
| `p_itfCfgAlmFeedbackOn` | `ITF_AlarmHandler_Config` |  | Get/Set configuration |
| `p_ItfFeedbackOff` | `ITF_DigitalInput_Config` |  | Get/Set configuration |
| `p_ItfFeedbackOn` | `ITF_DigitalInput_Config` |  | Get/Set configuration |
| `p_itfVvOff` | `ITF_DigitalOutput_Config` |  | Get/Set configuration |
| `p_itfVvOn` | `ITF_DigitalOutput_Config` |  | Get/Set configuration |
| `p_bCfgBiStable` | `BOOL` | FB_CM_Valve_Base_Config | Get/Set configuration |
| `p_bCfgStateOnError` | `E_CM_Valve_Base_StateOnError_Type` | FB_CM_Valve_Base_Config | Get/Set configuration |
| `p_tmCfgBiStableDelay` | `TIME` | FB_CM_Valve_Base_Config | Get/Set configuration |
| `p_stCfgEventEntry` | `TcEventEntry` | FB_CM_Base_Config | Optional. Event entry |
| `p_sInstancePath` | `T_MaxString` | FB_Base | Instance path of this FB. |

## Methods
<details>
<summary><strong>m_Main <em>(inherited from <a href="FB_Base-%28POU%29-GSBF_Common">FB_Base</a>)</em></strong></summary>

Main method of the FB
</details>
