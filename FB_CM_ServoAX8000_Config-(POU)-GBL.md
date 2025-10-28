

<div style="display: flex; gap: 12px; margin-bottom: 18px; flex-wrap: wrap;">
	<a href="GBL-library" style="background: #667eea; color: white; padding: 8px 18px; border-radius: 6px; text-decoration: none; font-weight: bold;">⬅️ Back to GBL Library</a>
	<a href="POUs-GBL.md" style="background: #764ba2; color: white; padding: 8px 18px; border-radius: 6px; text-decoration: none; font-weight: bold;">POUs (GBL)</a>
</div>

# FB_CM_ServoAX8000_Config (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Motion/CM_ServoAX8000/_Config/FB_CM_ServoAX8000_Config.TcPOU](GBL/POUs/4_Control_Modules/Motion/CM_ServoAX8000/_Config/FB_CM_ServoAX8000_Config.TcPOU)
## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)

## Class Diagram

```mermaid
classDiagram
    class FB_CM_ServoAX8000_Config {
        +m_Main() : FB_Base
        +p_bEnableManualReference
        +p_bMotorHasBrake
        +p_bReqPosAfterReference
        +p_eSetReferencetype
        +p_fReqPosAfterReference
        +p_fSetMaxRefDistance
        +p_fSetMaxTorque
        +p_fSetReferenceTorque
        +p_itfAlmNotRef
        +p_itfAlmRefRunning
        +p_itfAlmRefToLong
        +p_itfAlmServoDrive
        +p_itfDtReference
        +p_tmReferenceTimeOut
        +p_bEnableManualForward : FB_CM_Servo_Base_Config
        +p_bEnableManualReverse : FB_CM_Servo_Base_Config
        +p_itfAlmNotReady : FB_CM_Servo_Base_Config
        +p_bEnableCalibration : FB_CM_Encoder_Base_Config
        +p_eAxisType : FB_CM_Encoder_Base_Config
        +p_fSetReferencePos : FB_CM_Encoder_Base_Config
        +p_itfAlmAxis : FB_CM_Encoder_Base_Config
        +p_itfAlmServoCommand : FB_CM_Encoder_Base_Config
        +p_itfAlmWriteEncoderOffset : FB_CM_Encoder_Base_Config
        +p_bCfgEnable : FB_CM_Base_Config
        +p_stCfgEventEntry : FB_CM_Base_Config
        +p_sInstancePath : FB_Base
    }

    class FB_CM_Servo_Base_Config {
    }

    FB_CM_ServoAX8000_Config --|> FB_CM_Servo_Base_Config : extends

    class ITF_CM_ServoAX8000_Config {
        <<interface>>
    }

    FB_CM_ServoAX8000_Config ..|> ITF_CM_ServoAX8000_Config : implements
```


## Total Members Overview

| Inherited from | Name | Type | Description |
|---------------|------|------|-------------|
| FB_CM_ServoAX8000_Config | p_bEnableManualReference | Property |  |
| FB_CM_ServoAX8000_Config | p_bMotorHasBrake | Property |  |
| FB_CM_ServoAX8000_Config | p_bReqPosAfterReference | Property |  |
| FB_CM_ServoAX8000_Config | p_eSetReferencetype | Property |  |
| FB_CM_ServoAX8000_Config | p_fReqPosAfterReference | Property |  |
| FB_CM_ServoAX8000_Config | p_fSetMaxRefDistance | Property |  |
| FB_CM_ServoAX8000_Config | p_fSetMaxTorque | Property |  |
| FB_CM_ServoAX8000_Config | p_fSetReferenceTorque | Property |  |
| FB_CM_ServoAX8000_Config | p_itfAlmNotRef | Property |  |
| FB_CM_ServoAX8000_Config | p_itfAlmRefRunning | Property |  |
| FB_CM_ServoAX8000_Config | p_itfAlmRefToLong | Property |  |
| FB_CM_ServoAX8000_Config | p_itfAlmServoDrive | Property |  |
| FB_CM_ServoAX8000_Config | p_itfDtReference | Property |  |
| FB_CM_ServoAX8000_Config | p_tmReferenceTimeOut | Property |  |
| FB_Base | m_Main | Method | Main method of the FB |
| FB_CM_Servo_Base_Config | p_bEnableManualForward | Property |  |
| FB_CM_Servo_Base_Config | p_bEnableManualReverse | Property |  |
| FB_CM_Servo_Base_Config | p_itfAlmNotReady | Property |  |
| FB_CM_Encoder_Base_Config | p_bEnableCalibration | Property |  |
| FB_CM_Encoder_Base_Config | p_eAxisType | Property |  |
| FB_CM_Encoder_Base_Config | p_fSetReferencePos | Property |  |
| FB_CM_Encoder_Base_Config | p_itfAlmAxis | Property |  |
| FB_CM_Encoder_Base_Config | p_itfAlmServoCommand | Property |  |
| FB_CM_Encoder_Base_Config | p_itfAlmWriteEncoderOffset | Property |  |
| FB_CM_Base_Config | p_bCfgEnable | Property |  |
| FB_CM_Base_Config | p_stCfgEventEntry | Property |  |
| FB_Base | p_sInstancePath | Property |  |

## Relationships

### Inheritance/Extension

- Extends: [FB_CM_Servo_Base_Config](FB_CM_Servo_Base_Config-%28POU%29-GBL)




## Methods

<details>
<summary><strong>m_Main <em>(inherited from FB_Base)</em></strong></summary>

Main method of the FB
</details>
