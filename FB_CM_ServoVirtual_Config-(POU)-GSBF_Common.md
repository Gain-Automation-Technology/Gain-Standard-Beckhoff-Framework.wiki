
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/4_Control_Modules/Motion/CM_ServoVirtual/_Config/FB_CM_ServoVirtual_Config.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Motion/CM_ServoVirtual/_Config/FB_CM_ServoVirtual_Config.TcPOU)


# FB_CM_ServoVirtual_Config (FUNCTION_BLOCK)




## Contents

- [Class Diagram](#class-diagram)
- [Properties](#properties)
- [Methods](#methods)


## Class Diagram
```mermaid
classDiagram
    class FB_CM_ServoVirtual_Config {
        +p_bEnableManualForward : BOOL [FB_CM_Servo_Base_Config]
        +p_bEnableManualReverse : BOOL [FB_CM_Servo_Base_Config]
        +p_itfAlmNotReady : ITF_AlarmHandler_Config [FB_CM_Servo_Base_Config]
        +p_bEnableCalibration : BOOL [FB_CM_Encoder_Base_Config]
        +p_eAxisType : E_CM_Encoder_AxisType [FB_CM_Encoder_Base_Config]
        +p_fSetReferencePos : LREAL [FB_CM_Encoder_Base_Config]
        +p_itfAlmAxis : ITF_AlarmHandler_Config [FB_CM_Encoder_Base_Config]
        +p_itfAlmServoCommand : ITF_AlarmHandler_Config [FB_CM_Encoder_Base_Config]
        +p_itfAlmWriteEncoderOffset : ITF_AlarmHandler_Config [FB_CM_Encoder_Base_Config]
        +p_stCfgEventEntry : TcEventEntry [FB_CM_Base_Config]
        +p_sInstancePath : T_MaxString [FB_Base]
        +m_Main() [FB_Base]
    }

    class FB_CM_Servo_Base_Config {
    }

    FB_CM_ServoVirtual_Config --|> FB_CM_Servo_Base_Config : extends

    class ITF_CM_ServoVirtual_Config {
        <<interface>>
    }

    FB_CM_ServoVirtual_Config ..|> ITF_CM_ServoVirtual_Config : implements
```












## Properties
| Name | Type | Inherited From | Description |
| ---- | ---- | ---------- | ----------- |
| `p_bEnableManualForward` | `BOOL` | FB_CM_Servo_Base_Config | Get/Set configuration |
| `p_bEnableManualReverse` | `BOOL` | FB_CM_Servo_Base_Config | Get/Set configuration |
| `p_itfAlmNotReady` | `ITF_AlarmHandler_Config` | FB_CM_Servo_Base_Config | Get/Set configuration |
| `p_bEnableCalibration` | `BOOL` | FB_CM_Encoder_Base_Config | Get/Set configuration |
| `p_eAxisType` | `E_CM_Encoder_AxisType` | FB_CM_Encoder_Base_Config | Get/Set configuration |
| `p_fSetReferencePos` | `LREAL` | FB_CM_Encoder_Base_Config | Get/Set configuration |
| `p_itfAlmAxis` | `ITF_AlarmHandler_Config` | FB_CM_Encoder_Base_Config | Get/Set configuration |
| `p_itfAlmServoCommand` | `ITF_AlarmHandler_Config` | FB_CM_Encoder_Base_Config | Get/Set configuration |
| `p_itfAlmWriteEncoderOffset` | `ITF_AlarmHandler_Config` | FB_CM_Encoder_Base_Config | Get/Set configuration |
| `p_stCfgEventEntry` | `TcEventEntry` | FB_CM_Base_Config | Optional. Event entry |
| `p_sInstancePath` | `T_MaxString` | FB_Base | Instance path of this FB. |

## Methods
<details>
<summary><strong>m_Main <em>(inherited from <a href="FB_Base-%28POU%29-GSBF_Common">FB_Base</a>)</em></strong></summary>

Main method of the FB
</details>
