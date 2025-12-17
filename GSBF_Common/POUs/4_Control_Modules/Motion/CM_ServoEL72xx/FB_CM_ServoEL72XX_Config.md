
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/4_Control_Modules/Motion/CM_ServoEL72xx/_Config/FB_CM_ServoEL72XX_Config.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Motion/CM_ServoEL72xx/_Config/FB_CM_ServoEL72XX_Config.TcPOU)


# FB_CM_ServoEL72XX_Config (FUNCTION_BLOCK)




## Contents

- [Class Diagram](#class-diagram)
- [Properties](#properties)
- [Methods](#methods)


## Class Diagram
```mermaid
classDiagram
    class FB_CM_ServoEL72XX_Config {
        +p_bEnableManualReference : BOOL
        +p_bMotorHasBrake : BOOL
        +p_bReqPosAfterReference : BOOL
        +p_eSetReferencetype : E_CM_Servo_ReferenceSwitchType
        +p_fReqPosAfterReference : LREAL
        +p_fSetMaxRefDistance : LREAL
        +p_fSetMaxTorque : LREAL
        +p_fSetReferenceTorque : LREAL
        +p_itfAlmNotRef : ITF_AlarmHandler_Config
        +p_itfAlmRefRunning : ITF_AlarmHandler_Config
        +p_itfAlmRefToLong : ITF_AlarmHandler_Config
        +p_itfAlmServoDrive : ITF_AlarmHandler_Config
        +p_itfDtReference : itf_DigitalInput_Config
        +p_tmReferenceTimeOut : TIME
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

    FB_CM_ServoEL72XX_Config --|> FB_CM_Servo_Base_Config : extends

    class ITF_CM_ServoEL72XX_Config {
        <<interface>>
    }

    FB_CM_ServoEL72XX_Config ..|> ITF_CM_ServoEL72XX_Config : implements
```










## Properties
| Name | Type | Inherited From | Description |
| ---- | ---- | ---------- | ----------- |
| `p_bEnableManualReference` | `BOOL` |  | Get/Set configuration |
| `p_bMotorHasBrake` | `BOOL` |  | Get/Set configuration |
| `p_bReqPosAfterReference` | `BOOL` |  | Get/Set configuration |
| `p_eSetReferencetype` | `E_CM_Servo_ReferenceSwitchType` |  | Get/Set configuration |
| `p_fReqPosAfterReference` | `LREAL` |  | Get/Set configuration |
| `p_fSetMaxRefDistance` | `LREAL` |  | Get/Set configuration |
| `p_fSetMaxTorque` | `LREAL` |  | Get/Set configuration |
| `p_fSetReferenceTorque` | `LREAL` |  | Get/Set configuration |
| `p_itfAlmNotRef` | `ITF_AlarmHandler_Config` |  | Get/Set configuration |
| `p_itfAlmRefRunning` | `ITF_AlarmHandler_Config` |  | Get/Set configuration |
| `p_itfAlmRefToLong` | `ITF_AlarmHandler_Config` |  | Get/Set configuration |
| `p_itfAlmServoDrive` | `ITF_AlarmHandler_Config` |  | Get/Set configuration |
| `p_itfDtReference` | `itf_DigitalInput_Config` |  | Get/Set configuration |
| `p_tmReferenceTimeOut` | `TIME` |  | Get/Set configuration |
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
| `p_sInstancePath` | `T_MaxString` | FB_Base |  |

## Methods
<details>
<summary><strong>m_Main <em>(inherited from <a href="GSBF_Common/POUs/5_Auxiliary/Base/FB_Base">FB_Base</a>)</em></strong></summary>

Main method of the FB
</details>
