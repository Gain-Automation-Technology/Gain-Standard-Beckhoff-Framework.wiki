
<div style="margin-bottom: 12px;">
	<a href="../" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

# FB_CM_Servo_Virtual_Alarms (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Motion/CM_Servo_Virtual/_Alarms/FB_CM_Servo_Virtual_Alarms.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Motion/CM_Servo_Virtual/_Alarms/FB_CM_Servo_Virtual_Alarms.TcPOU)

## Contents

- [Class Diagram](#class-diagram)

## Class Diagram

```mermaid
classDiagram
    class FB_CM_Servo_Virtual_Alarms {
        +m_AddHmi(): BOOL
    }

    class FB_CM_Servo_Base_Alarms {
    }

    FB_CM_Servo_Virtual_Alarms --|> FB_CM_Servo_Base_Alarms : extends

    class ITF_CM_Servo_Virtual_Alarms {
        <<interface>>
    }

    FB_CM_Servo_Virtual_Alarms ..|> ITF_CM_Servo_Virtual_Alarms : implements
```

## Relationships

### Inheritance/Extension

- Extends: [FB_CM_Servo_Base_Alarms](FB_CM_Servo_Base_Alarms-%28POU%29-GBL)
### Interfaces/Implements

- Implements: `ITF_CM_Servo_Virtual_Alarms`


