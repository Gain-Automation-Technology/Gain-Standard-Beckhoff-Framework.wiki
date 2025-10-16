# FB_CM_Encoder_Base_Config (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Motion/CM_Encoder_Base/_Config/FB_CM_Encoder_Base_Config.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Motion/CM_Encoder_Base/_Config/FB_CM_Encoder_Base_Config.TcPOU)

## Contents

- [Class Diagram](#class-diagram)
- [Locals](#locals)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class FB_CM_Encoder_Base_Config {
        +m_AddHmi(): BOOL
        +p_bEnableCalibration
        +p_eAxisType
        +p_fSetReferencePos
    }

    class FB_CM_Base_Config {
    }

    FB_CM_Encoder_Base_Config --|> FB_CM_Base_Config : extends

    class ITF_CM_Encoder_Base_Config {
        <<interface>>
    }

    FB_CM_Encoder_Base_Config ..|> ITF_CM_Encoder_Base_Config : implements
```

## Relationships

### Inheritance/Extension

- Extends: [FB_CM_Base_Config](FB_CM_Base_Config-%28POU%29-GBL)
### Interfaces/Implements

- Implements: `ITF_CM_Encoder_Base_Config`

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_itfAlmServoCommand` |`ITF_AlarmHandler_Config`| `` | Error function commands |
| `s_itfAlmWriteEncoderOffset` |`ITF_AlarmHandler_Config`| `` | Timeout uploading encoder offset |
| `s_itfAlmAxis` |`ITF_AlarmHandler_Config`| `` | NC axis has an alarm |
| `s_eAxisType` |[E_CM_Encoder_AxisType](E_CM_Encoder_AxisType-%28DUT%29-GBL)| `` | Axis type - used for sending the act pos to hmi |
| `s_bEnableCalibration` |`BOOL`| `` | Enable Calibration button only available with an absolute encoder |
| `s_fSetReferencePos` |`LREAL`| `` | Reference position |


## Properties

<details>
<summary><strong>p_bEnableCalibration</strong></summary>

```st
PROPERTY p_bEnableCalibration
```

</details>

<details>
<summary><strong>p_eAxisType</strong></summary>

```st
PROPERTY p_eAxisType
```

</details>

<details>
<summary><strong>p_fSetReferencePos</strong></summary>

```st
PROPERTY p_fSetReferencePos
```

</details>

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

