
<div style="margin-bottom: 12px;">
	<a href="GBL-library" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Motion/CM_Servo_Virtual/_Alarms/FB_CM_Servo_Virtual_Alarms.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Motion/CM_Servo_Virtual/_Alarms/FB_CM_Servo_Virtual_Alarms.TcPOU)

# FB_CM_Servo_Virtual_Alarms (FUNCTION_BLOCK)

## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)

## Class Diagram

```mermaid
classDiagram
    class FB_CM_Servo_Virtual_Alarms {
        +m_Main() : FB_Base
        +p_itfAlmNotReady : FB_CM_Servo_Base_Alarms
        +p_itfAlmAxis : FB_CM_Encoder_Base_Alarms
        +p_itfAlmServoCommand : FB_CM_Encoder_Base_Alarms
        +p_itfAlmWriteEncoderOffset : FB_CM_Encoder_Base_Alarms
        +p_sInstancePath : FB_Base
    }

    class FB_CM_Servo_Base_Alarms {
    }

    FB_CM_Servo_Virtual_Alarms --|> FB_CM_Servo_Base_Alarms : extends

    class ITF_CM_Servo_Virtual_Alarms {
        <<interface>>
    }

    FB_CM_Servo_Virtual_Alarms ..|> ITF_CM_Servo_Virtual_Alarms : implements
```


## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
|------|------|----------|---------------|-------------|
| m_Main | Method |  | [FB_Base](FB_Base-%28POU%29-GBL) | Main method of the FB |
| [p_itfAlmAxis](ITF_AlarmHandler-%28ITF%29-GBL) | Property | ITF_AlarmHandler | [FB_CM_Encoder_Base_Alarms](FB_CM_Encoder_Base_Alarms-%28POU%29-GBL) | Get/Set alarm interface |
| [p_itfAlmNotReady](ITF_AlarmHandler-%28ITF%29-GBL) | Property | ITF_AlarmHandler | [FB_CM_Servo_Base_Alarms](FB_CM_Servo_Base_Alarms-%28POU%29-GBL) | Get/Set alarm interface |
| [p_itfAlmServoCommand](ITF_AlarmHandler-%28ITF%29-GBL) | Property | ITF_AlarmHandler | [FB_CM_Encoder_Base_Alarms](FB_CM_Encoder_Base_Alarms-%28POU%29-GBL) | Get/Set alarm interface |
| [p_itfAlmWriteEncoderOffset](ITF_AlarmHandler-%28ITF%29-GBL) | Property | ITF_AlarmHandler | [FB_CM_Encoder_Base_Alarms](FB_CM_Encoder_Base_Alarms-%28POU%29-GBL) | Get/Set alarm interface |
| p_sInstancePath | Property | T_MaxString | [FB_Base](FB_Base-%28POU%29-GBL) |  |

## Relationships

### Inheritance/Extension

- Extends: [FB_CM_Servo_Base_Alarms](FB_CM_Servo_Base_Alarms-%28POU%29-GBL)




## Methods

<details>
<summary><strong>m_Main <em>(inherited from <a href="FB_Base-%28POU%29-GBL">FB_Base</a>)</em></strong></summary>

Main method of the FB
</details>
