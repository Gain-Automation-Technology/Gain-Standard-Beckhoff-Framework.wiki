

<div style="display: flex; gap: 12px; margin-bottom: 18px; flex-wrap: wrap;">
	<a href="GBL-library" style="background: #667eea; color: white; padding: 8px 18px; border-radius: 6px; text-decoration: none; font-weight: bold;">⬅️ Back to GBL Library</a>
	<a href="POUs-GBL.md" style="background: #764ba2; color: white; padding: 8px 18px; border-radius: 6px; text-decoration: none; font-weight: bold;">POUs (GBL)</a>
</div>

# FB_CM_Servo_Virtual_Config (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Motion/CM_Servo_Virtual/_Config/FB_CM_Servo_Virtual_Config.TcPOU](GBL/POUs/4_Control_Modules/Motion/CM_Servo_Virtual/_Config/FB_CM_Servo_Virtual_Config.TcPOU)
## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)

## Class Diagram

```mermaid
classDiagram
    class FB_CM_Servo_Virtual_Config {
        +m_Main() : FB_Base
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

    FB_CM_Servo_Virtual_Config --|> FB_CM_Servo_Base_Config : extends

    class ITF_CM_Servo_Virtual_Config {
        <<interface>>
    }

    FB_CM_Servo_Virtual_Config ..|> ITF_CM_Servo_Virtual_Config : implements
```


## Total Members Overview

| Inherited from | Name | Type | Description |
|---------------|------|------|-------------|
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
