
<div style="margin-bottom: 12px;">
	<a href="../" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

# FB_CM_Servo_Base_Alarms (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Motion/CM_Servo_Base/_Alarms/FB_CM_Servo_Base_Alarms.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Motion/CM_Servo_Base/_Alarms/FB_CM_Servo_Base_Alarms.TcPOU)

## Contents

- [Class Diagram](#class-diagram)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class FB_CM_Servo_Base_Alarms {
        +m_AddHmi(): BOOL
        +p_itfAlmNotReady
    }

    class FB_CM_Encoder_Base_Alarms {
    }

    FB_CM_Servo_Base_Alarms --|> FB_CM_Encoder_Base_Alarms : extends

    class ITF_CM_Servo_Base_Alarms {
        <<interface>>
    }

    FB_CM_Servo_Base_Alarms ..|> ITF_CM_Servo_Base_Alarms : implements
```

## Relationships

### Inheritance/Extension

- Extends: [FB_CM_Encoder_Base_Alarms](FB_CM_Encoder_Base_Alarms-%28POU%29-GBL)
### Interfaces/Implements

- Implements: `ITF_CM_Servo_Base_Alarms`


## Properties

<details>
<summary><strong>p_itfAlmNotReady</strong></summary>

```st
PROPERTY p_itfAlmNotReady
```

</details>

