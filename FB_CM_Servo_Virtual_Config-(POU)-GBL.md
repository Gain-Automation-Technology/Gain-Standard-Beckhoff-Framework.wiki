
<div style="margin-bottom: 12px;">
	<a href="GBL-library" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Motion/CM_Servo_Virtual/_Config/FB_CM_Servo_Virtual_Config.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Motion/CM_Servo_Virtual/_Config/FB_CM_Servo_Virtual_Config.TcPOU)

# FB_CM_Servo_Virtual_Config (FUNCTION_BLOCK)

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

| Name | Type | DataType | Inherited from | Description |
|------|------|----------|---------------|-------------|
| m_Main | Method |  | [FB_Base](FB_Base-%28POU%29-GBL) | Main method of the FB |
| p_bCfgEnable | Property | BOOL | [FB_CM_Base_Config](FB_CM_Base_Config-%28POU%29-GBL) | Get/Set configuration |
| p_bEnableCalibration | Property | BOOL | [FB_CM_Encoder_Base_Config](FB_CM_Encoder_Base_Config-%28POU%29-GBL) | Get/Set configuration |
| p_bEnableManualForward | Property | BOOL | [FB_CM_Servo_Base_Config](FB_CM_Servo_Base_Config-%28POU%29-GBL) | Get/Set configuration |
| p_bEnableManualReverse | Property | BOOL | [FB_CM_Servo_Base_Config](FB_CM_Servo_Base_Config-%28POU%29-GBL) | Get/Set configuration |
| [p_eAxisType](E_CM_Encoder_AxisType-%28DUT%29-GBL) | Property | E_CM_Encoder_AxisType | [FB_CM_Encoder_Base_Config](FB_CM_Encoder_Base_Config-%28POU%29-GBL) | Get/Set configuration |
| p_fSetReferencePos | Property | LREAL | [FB_CM_Encoder_Base_Config](FB_CM_Encoder_Base_Config-%28POU%29-GBL) | Get/Set configuration |
| [p_itfAlmAxis](ITF_AlarmHandler_Config-%28ITF%29-GBL) | Property | ITF_AlarmHandler_Config | [FB_CM_Encoder_Base_Config](FB_CM_Encoder_Base_Config-%28POU%29-GBL) | Get/Set configuration |
| [p_itfAlmNotReady](ITF_AlarmHandler_Config-%28ITF%29-GBL) | Property | ITF_AlarmHandler_Config | [FB_CM_Servo_Base_Config](FB_CM_Servo_Base_Config-%28POU%29-GBL) | Get/Set configuration |
| [p_itfAlmServoCommand](ITF_AlarmHandler_Config-%28ITF%29-GBL) | Property | ITF_AlarmHandler_Config | [FB_CM_Encoder_Base_Config](FB_CM_Encoder_Base_Config-%28POU%29-GBL) | Get/Set configuration |
| [p_itfAlmWriteEncoderOffset](ITF_AlarmHandler_Config-%28ITF%29-GBL) | Property | ITF_AlarmHandler_Config | [FB_CM_Encoder_Base_Config](FB_CM_Encoder_Base_Config-%28POU%29-GBL) | Get/Set configuration |
| p_sInstancePath | Property | T_MaxString | [FB_Base](FB_Base-%28POU%29-GBL) |  |
| p_stCfgEventEntry | Property | TcEventEntry | [FB_CM_Base_Config](FB_CM_Base_Config-%28POU%29-GBL) | Optional. Event entry |

## Relationships

### Inheritance/Extension

- Extends: [FB_CM_Servo_Base_Config](FB_CM_Servo_Base_Config-%28POU%29-GBL)




## Methods

<details>
<summary><strong>m_Main <em>(inherited from <a href="FB_Base-%28POU%29-GBL">FB_Base</a>)</em></strong></summary>

Main method of the FB
</details>
