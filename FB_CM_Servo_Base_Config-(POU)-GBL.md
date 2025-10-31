
<div style="margin-bottom: 12px;">
	<a href="GBL-library" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Motion/CM_Servo_Base/_Config/FB_CM_Servo_Base_Config.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Motion/CM_Servo_Base/_Config/FB_CM_Servo_Base_Config.TcPOU)

# FB_CM_Servo_Base_Config (FUNCTION_BLOCK)

## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)

## Class Diagram

```mermaid
classDiagram
    class FB_CM_Servo_Base_Config {
        +m_Main() : FB_Base
        +p_bEnableManualForward
        +p_bEnableManualReverse
        +p_itfAlmNotReady
        +p_bEnableCalibration : FB_CM_Encoder_Base_Config
        +p_eAxisType : FB_CM_Encoder_Base_Config
        +p_fSetReferencePos : FB_CM_Encoder_Base_Config
        +p_itfAlmAxis : FB_CM_Encoder_Base_Config
        +p_itfAlmServoCommand : FB_CM_Encoder_Base_Config
        +p_itfAlmWriteEncoderOffset : FB_CM_Encoder_Base_Config
        +p_bCfgEnable : FB_CM_Base_Config
        +p_stCfgEventEntry : FB_CM_Base_Config
        +p_sInstancePath : FB_Base
        +s_itfAlmNotReady : ITF_AlarmHandler_Config
        +s_bEnableManualForward : BOOL
        +s_bEnableManualReverse : BOOL
    }

    class FB_CM_Encoder_Base_Config {
    }

    FB_CM_Servo_Base_Config --|> FB_CM_Encoder_Base_Config : extends

    class ITF_CM_Servo_Base_Config {
        <<interface>>
    }

    FB_CM_Servo_Base_Config ..|> ITF_CM_Servo_Base_Config : implements
```


## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
|------|------|----------|---------------|-------------|
| m_Main | Method |  | FB_Base | Main method of the FB |
| p_bCfgEnable | Property |  | FB_CM_Base_Config | Get/Set configuration |
| p_bEnableCalibration | Property |  | FB_CM_Encoder_Base_Config | Get/Set configuration |
| p_bEnableManualForward | Property |  | FB_CM_Servo_Base_Config | Get/Set configuration |
| p_bEnableManualReverse | Property |  | FB_CM_Servo_Base_Config | Get/Set configuration |
| p_eAxisType | Property |  | FB_CM_Encoder_Base_Config | Get/Set configuration |
| p_fSetReferencePos | Property |  | FB_CM_Encoder_Base_Config | Get/Set configuration |
| p_itfAlmAxis | Property |  | FB_CM_Encoder_Base_Config | Get/Set configuration |
| p_itfAlmNotReady | Property |  | FB_CM_Servo_Base_Config | Get/Set configuration |
| p_itfAlmServoCommand | Property |  | FB_CM_Encoder_Base_Config | Get/Set configuration |
| p_itfAlmWriteEncoderOffset | Property |  | FB_CM_Encoder_Base_Config | Get/Set configuration |
| p_sInstancePath | Property | = &#39;call&#39;} | FB_Base |  |
| p_stCfgEventEntry | Property |  | FB_CM_Base_Config | Optional. Event entry |

## Relationships

### Inheritance/Extension

- Extends: [FB_CM_Encoder_Base_Config](FB_CM_Encoder_Base_Config-%28POU%29-GBL)




## Methods

<details>
<summary><strong>m_Main <em>(inherited from FB_Base)</em></strong></summary>

Main method of the FB
</details>
