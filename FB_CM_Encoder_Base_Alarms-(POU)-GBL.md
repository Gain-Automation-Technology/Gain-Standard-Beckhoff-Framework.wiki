# FB_CM_Encoder_Base_Alarms (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Motion/CM_Encoder_Base/_Alarms/FB_CM_Encoder_Base_Alarms.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Motion/CM_Encoder_Base/_Alarms/FB_CM_Encoder_Base_Alarms.TcPOU)

## Contents

- [Class Diagram](#class-diagram)
- [Locals](#locals)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class FB_CM_Encoder_Base_Alarms {
        +m_AddHmi(): BOOL
        +p_itfAlmAxis
        +p_itfAlmServoCommand
        +p_itfAlmWriteEncoderOffset
    }

    class FB_Base {
    }

    FB_CM_Encoder_Base_Alarms --|> FB_Base : extends

    class ITF_CM_Encoder_Base_Alarms {
        <<interface>>
    }

    FB_CM_Encoder_Base_Alarms ..|> ITF_CM_Encoder_Base_Alarms : implements
```

## Relationships

### Inheritance/Extension

- Extends: [FB_Base](FB_Base-%28POU%29-GBL)
### Interfaces/Implements

- Implements: `ITF_CM_Encoder_Base_Alarms`

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_fbAlmAxis` |`FB_AlarmHandler`| `` | Error message from nc axis. Errorcode in s_stHmi. nErrorCode |
| `s_fbAlmServoCommand` |`FB_AlarmHandler`| `` | Error function commands |
| `s_fbAlmWriteEncoderOffset` |`FB_AlarmHandler`| `` | Timeout uploading encoder offset |


## Properties

<details>
<summary><strong>p_itfAlmAxis</strong></summary>

```st
PROPERTY p_itfAlmAxis
```

</details>

<details>
<summary><strong>p_itfAlmServoCommand</strong></summary>

```st
PROPERTY p_itfAlmServoCommand
```

</details>

<details>
<summary><strong>p_itfAlmWriteEncoderOffset</strong></summary>

```st
PROPERTY p_itfAlmWriteEncoderOffset
```

</details>

