

<div style="display: flex; gap: 12px; margin-bottom: 18px; flex-wrap: wrap;">
	<a href="GBL-library" style="background: #667eea; color: white; padding: 8px 18px; border-radius: 6px; text-decoration: none; font-weight: bold;">⬅️ Back to GBL Library</a>
	<a href="POUs-GBL.md" style="background: #764ba2; color: white; padding: 8px 18px; border-radius: 6px; text-decoration: none; font-weight: bold;">POUs (GBL)</a>
</div>

# FB_CM_ServoStepper_Alarms (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Motion/CM_ServoStepper/_Alarms/FB_CM_ServoStepper_Alarms.TcPOU](GBL/POUs/4_Control_Modules/Motion/CM_ServoStepper/_Alarms/FB_CM_ServoStepper_Alarms.TcPOU)
## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)

## Class Diagram

```mermaid
classDiagram
    class FB_CM_ServoStepper_Alarms {
        +m_Main() : FB_Base
        +p_itfAlmNotRef
        +p_itfAlmRefRunning
        +p_itfAlmRefToLong
        +p_itfAlmServoDrive
        +p_itfAlmNotReady : FB_CM_Servo_Base_Alarms
        +p_itfAlmAxis : FB_CM_Encoder_Base_Alarms
        +p_itfAlmServoCommand : FB_CM_Encoder_Base_Alarms
        +p_itfAlmWriteEncoderOffset : FB_CM_Encoder_Base_Alarms
        +p_sInstancePath : FB_Base
    }

    class FB_CM_Servo_Base_Alarms {
    }

    FB_CM_ServoStepper_Alarms --|> FB_CM_Servo_Base_Alarms : extends

    class ITF_CM_ServoStepper_Alarms {
        <<interface>>
    }

    FB_CM_ServoStepper_Alarms ..|> ITF_CM_ServoStepper_Alarms : implements
```


## Total Members Overview

| Inherited from | Name | Type | Description |
|---------------|------|------|-------------|
| FB_CM_ServoStepper_Alarms | p_itfAlmNotRef | Property |  |
| FB_CM_ServoStepper_Alarms | p_itfAlmRefRunning | Property |  |
| FB_CM_ServoStepper_Alarms | p_itfAlmRefToLong | Property |  |
| FB_CM_ServoStepper_Alarms | p_itfAlmServoDrive | Property |  |
| FB_Base | m_Main | Method | Main method of the FB |
| FB_CM_Servo_Base_Alarms | p_itfAlmNotReady | Property |  |
| FB_CM_Encoder_Base_Alarms | p_itfAlmAxis | Property |  |
| FB_CM_Encoder_Base_Alarms | p_itfAlmServoCommand | Property |  |
| FB_CM_Encoder_Base_Alarms | p_itfAlmWriteEncoderOffset | Property |  |
| FB_Base | p_sInstancePath | Property |  |

## Relationships

### Inheritance/Extension

- Extends: [FB_CM_Servo_Base_Alarms](FB_CM_Servo_Base_Alarms-%28POU%29-GBL)




## Methods

<details>
<summary><strong>m_Main <em>(inherited from FB_Base)</em></strong></summary>

Main method of the FB
</details>
