# FB_CM_ServoStepper_Alarms (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Motion/CM_ServoStepper/_Alarms/FB_CM_ServoStepper_Alarms.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Motion/CM_ServoStepper/_Alarms/FB_CM_ServoStepper_Alarms.TcPOU)

## Contents

- [Class Diagram](#class-diagram)
- [Locals](#locals)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class FB_CM_ServoStepper_Alarms {
        +m_AddHmi(): BOOL
        +p_itfAlmNotRef
        +p_itfAlmRefRunning
        +p_itfAlmRefToLong
    }

    class FB_CM_Servo_Base_Alarms {
    }

    FB_CM_ServoStepper_Alarms --|> FB_CM_Servo_Base_Alarms : extends

    class ITF_CM_ServoStepper_Alarms {
        <<interface>>
    }

    FB_CM_ServoStepper_Alarms ..|> ITF_CM_ServoStepper_Alarms : implements
```

## Relationships

### Inheritance/Extension

- Extends: [FB_CM_Servo_Base_Alarms](FB_CM_Servo_Base_Alarms-%28POU%29-GBL)
### Interfaces/Implements

- Implements: `ITF_CM_ServoStepper_Alarms`

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_fbAlmServoDrive` |`FB_AlarmHandler`| `` | Error message from servo drive. Errorcode in s_stHmi. nErrorCode |
| `s_fbAlmRefToLong` |`FB_AlarmHandler`| `` | The traveling distance is too long at a reference run |
| `s_fbAlmRefRunning` |`FB_AlarmHandler`| `` | Reference run is active |
| `s_fbAlmNotRef` |`FB_AlarmHandler`| `` | The drive must be referenced |


## Properties

<details>
<summary><strong>p_itfAlmNotRef</strong></summary>

```st
PROPERTY p_itfAlmNotRef
```

</details>

<details>
<summary><strong>p_itfAlmRefRunning</strong></summary>

```st
PROPERTY p_itfAlmRefRunning
```

</details>

<details>
<summary><strong>p_itfAlmRefToLong</strong></summary>

```st
PROPERTY p_itfAlmRefToLong
```

</details>

<details>
<summary><strong>p_itfAlmServoDrive</strong></summary>

```st
PROPERTY p_itfAlmServoDrive
```

</details>

