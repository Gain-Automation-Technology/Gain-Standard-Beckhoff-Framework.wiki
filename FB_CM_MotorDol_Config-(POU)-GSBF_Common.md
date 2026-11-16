
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/4_Control_Modules/Motor/CM_MotorDol/CM_MotorDol/_Config/FB_CM_MotorDol_Config.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Motor/CM_MotorDol/CM_MotorDol/_Config/FB_CM_MotorDol_Config.TcPOU)


# FB_CM_MotorDol_Config (FUNCTION_BLOCK)




## Contents

- [Class Diagram](#class-diagram)
- [Properties](#properties)
- [Methods](#methods)


## Class Diagram
```mermaid
classDiagram
    class FB_CM_MotorDol_Config {
        +p_itfAlmFeedbackFwd : ITF_AlarmHandler_Config
        +p_itfAlmFeedbackRev : ITF_AlarmHandler_Config
        +p_itfAlmThermal : ITF_AlarmHandler_Config
        +p_itfFbForward : itf_DigitalInput_Config
        +p_itfFbReverse : itf_DigitalInput_Config
        +p_itfForward : itf_DigitalOutput_Config
        +p_itfReverse : itf_DigitalOutput_Config
        +p_itfStart : itf_DigitalOutput_Config
        +p_itfThThermOk : itf_DigitalInput_Config
        +p_bCfgEnableReverse : BOOL [FB_CM_Motor_Base_Config]
        +p_tmCfgOutputStartDelay : TIME [FB_CM_Motor_Base_Config]
        +p_tmCfgReversingDelay : TIME [FB_CM_Motor_Base_Config]
        +p_tmCfgStartDelay : TIME [FB_CM_Motor_Base_Config]
        +p_stCfgEventEntry : TcEventEntry [FB_CM_Base_Config]
        +p_sInstancePath : T_MaxString [FB_Base]
        +m_Main() [FB_Base]
    }

    class FB_CM_Motor_Base_Config {
    }

    FB_CM_MotorDol_Config --|> FB_CM_Motor_Base_Config : extends

    class ITF_CM_MotorDol_Config {
        <<interface>>
    }

    FB_CM_MotorDol_Config ..|> ITF_CM_MotorDol_Config : implements
```












## Properties
| Name | Type | Inherited From | Description |
| ---- | ---- | ---------- | ----------- |
| `p_itfAlmFeedbackFwd` | `ITF_AlarmHandler_Config` |  | Get/Set configuration |
| `p_itfAlmFeedbackRev` | `ITF_AlarmHandler_Config` |  | Get/Set configuration |
| `p_itfAlmThermal` | `ITF_AlarmHandler_Config` |  | Get/Set configuration |
| `p_itfFbForward` | `itf_DigitalInput_Config` |  | Get/Set configuration |
| `p_itfFbReverse` | `itf_DigitalInput_Config` |  | Get/Set configuration |
| `p_itfForward` | `itf_DigitalOutput_Config` |  | Get/Set configuration |
| `p_itfReverse` | `itf_DigitalOutput_Config` |  | Get/Set configuration |
| `p_itfStart` | `itf_DigitalOutput_Config` |  | Get/Set configuration |
| `p_itfThThermOk` | `itf_DigitalInput_Config` |  | Get/Set configuration |
| `p_bCfgEnableReverse` | `BOOL` | FB_CM_Motor_Base_Config | Get/Set configuration |
| `p_tmCfgOutputStartDelay` | `TIME` | FB_CM_Motor_Base_Config | Get/Set configuration |
| `p_tmCfgReversingDelay` | `TIME` | FB_CM_Motor_Base_Config | Get/Set configuration |
| `p_tmCfgStartDelay` | `TIME` | FB_CM_Motor_Base_Config | Get/Set configuration |
| `p_stCfgEventEntry` | `TcEventEntry` | FB_CM_Base_Config | Optional. Event entry |
| `p_sInstancePath` | `T_MaxString` | FB_Base | Instance path of this FB. |

## Methods
<details>
<summary><strong>m_Main <em>(inherited from <a href="FB_Base-%28POU%29-GSBF_Common">FB_Base</a>)</em></strong></summary>

Main method of the FB
</details>
