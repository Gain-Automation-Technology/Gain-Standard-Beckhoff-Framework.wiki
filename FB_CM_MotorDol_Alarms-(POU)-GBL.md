# FB_CM_MotorDol_Alarms (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Motor/CM_MotorDol/CM_MotorDol/_Alarms/FB_CM_MotorDol_Alarms.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Motor/CM_MotorDol/CM_MotorDol/_Alarms/FB_CM_MotorDol_Alarms.TcPOU)

## Contents

- [Class Diagram](#class-diagram)
- [Locals](#locals)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class FB_CM_MotorDol_Alarms {
        +m_AddHmi(): BOOL
        +p_itfAlmFeedbackFwd
        +p_itfAlmFeedbackRev
        +p_itfAlmThermal
    }

    class FB_Base {
    }

    FB_CM_MotorDol_Alarms --|> FB_Base : extends

    class ITF_CM_MotorDol_Alarms {
        <<interface>>
    }

    FB_CM_MotorDol_Alarms ..|> ITF_CM_MotorDol_Alarms : implements
```

## Relationships

### Inheritance/Extension

- Extends: [FB_Base](FB_Base-%28POU%29-GBL)
### Interfaces/Implements

- Implements: `ITF_CM_MotorDol_Alarms`

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_fbAlmThermal` |`FB_AlarmHandler`| `` |  |
| `s_fbAlmFeedbackFwd` |`FB_AlarmHandler`| `` |  |
| `s_fbAlmFeedbackRev` |`FB_AlarmHandler`| `` |  |


## Properties

<details>
<summary><strong>p_itfAlmFeedbackFwd</strong></summary>

```st
PROPERTY p_itfAlmFeedbackFwd
```

</details>

<details>
<summary><strong>p_itfAlmFeedbackRev</strong></summary>

```st
PROPERTY p_itfAlmFeedbackRev
```

</details>

<details>
<summary><strong>p_itfAlmThermal</strong></summary>

```st
PROPERTY p_itfAlmThermal
```

</details>

