# CM_Servo_Virtual (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Motion/CM_Servo_Virtual/CM_Servo_Virtual.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Motion/CM_Servo_Virtual/CM_Servo_Virtual.TcPOU)

## Contents

- [Class Diagram](#class-diagram)

## Class Diagram

```mermaid
classDiagram
    class CM_Servo_Virtual {
        +m_AddHmi(): BOOL
    }

    class CM_Servo_Base {
    }

    CM_Servo_Virtual --|> CM_Servo_Base : extends
```

## Relationships

### Inheritance/Extension

- Extends: [CM_Servo_Base](CM_Servo_Base-%28POU%29-GBL)
### Interfaces/Implements

- Implements: —
# !


