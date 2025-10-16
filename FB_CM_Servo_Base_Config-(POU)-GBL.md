# FB_CM_Servo_Base_Config (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Motion/CM_Servo_Base/_Config/FB_CM_Servo_Base_Config.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Motion/CM_Servo_Base/_Config/FB_CM_Servo_Base_Config.TcPOU)

## Contents

- [Class Diagram](#class-diagram)
- [Locals](#locals)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class FB_CM_Servo_Base_Config {
        +m_AddHmi(): BOOL
        +p_bEnableManualForward
        +p_bEnableManualReverse
        +p_itfAlmNotReady
    }

    class FB_CM_Encoder_Base_Config {
    }

    FB_CM_Servo_Base_Config --|> FB_CM_Encoder_Base_Config : extends

    class ITF_CM_Servo_Base_Config {
        <<interface>>
    }

    FB_CM_Servo_Base_Config ..|> ITF_CM_Servo_Base_Config : implements
```

## Relationships

### Inheritance/Extension

- Extends: [FB_CM_Encoder_Base_Config](FB_CM_Encoder_Base_Config-%28POU%29-GBL)
### Interfaces/Implements

- Implements: `ITF_CM_Servo_Base_Config`

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_itfAlmNotReady` |`ITF_AlarmHandler_Config`| `` | The drive has no power |
| `s_bEnableManualForward` |`BOOL`| `` | Manual forward enabled |
| `s_bEnableManualReverse` |`BOOL`| `` | Manual Reverse enabled |


## Properties

<details>
<summary><strong>p_bEnableManualForward</strong></summary>

```st
PROPERTY p_bEnableManualForward
```

</details>

<details>
<summary><strong>p_bEnableManualReverse</strong></summary>

```st
PROPERTY p_bEnableManualReverse
```

</details>

<details>
<summary><strong>p_itfAlmNotReady</strong></summary>

```st
PROPERTY p_itfAlmNotReady
```

</details>

