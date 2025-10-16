# FB_CM_MotorDol_Config (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Motor/CM_MotorDol/CM_MotorDol/_Config/FB_CM_MotorDol_Config.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Motor/CM_MotorDol/CM_MotorDol/_Config/FB_CM_MotorDol_Config.TcPOU)

## Contents

- [Class Diagram](#class-diagram)
- [Locals](#locals)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class FB_CM_MotorDol_Config {
        +m_AddHmi(): BOOL
        +p_itfAlmFeedbackFwd
        +p_itfAlmFeedbackRev
        +p_itfAlmThermal
    }

    class FB_CM_MotorDol_Base_Config {
    }

    FB_CM_MotorDol_Config --|> FB_CM_MotorDol_Base_Config : extends

    class ITF_CM_MotorDol_Config {
        <<interface>>
    }

    FB_CM_MotorDol_Config ..|> ITF_CM_MotorDol_Config : implements
```

## Relationships

### Inheritance/Extension

- Extends: [FB_CM_MotorDol_Base_Config](FB_CM_MotorDol_Base_Config-%28POU%29-GBL)
### Interfaces/Implements

- Implements: `ITF_CM_MotorDol_Config`

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_itfThThermOk` |`ITF_DigitalInput_Config`| `` |  |
| `s_itfFbForward` |`ITF_DigitalInput_Config`| `` |  |
| `s_itfFbReverse` |`ITF_DigitalInput_Config`| `` |  |
| `s_itfStart` |`ITF_DigitalOutput_Config`| `` |  |
| `s_itfForward` |`ITF_DigitalOutput_Config`| `` |  |
| `s_itfReverse` |`ITF_DigitalOutput_Config`| `` |  |
| `s_itfAlmThermal` |`ITF_AlarmHandler_Config`| `` |  |
| `s_itfAlmFeedbackFwd` |`ITF_AlarmHandler_Config`| `` |  |
| `s_itfAlmFeedbackRev` |`ITF_AlarmHandler_Config`| `` |  |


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

<details>
<summary><strong>p_itfFbForward</strong></summary>

```st
PROPERTY p_itfFbForward
```

</details>

<details>
<summary><strong>p_itfFbReverse</strong></summary>

```st
PROPERTY p_itfFbReverse
```

</details>

<details>
<summary><strong>p_itfForward</strong></summary>

```st
PROPERTY p_itfForward
```

</details>

<details>
<summary><strong>p_itfReverse</strong></summary>

```st
PROPERTY p_itfReverse
```

</details>

<details>
<summary><strong>p_itfStart</strong></summary>

```st
PROPERTY p_itfStart
```

</details>

<details>
<summary><strong>p_itfThThermOk</strong></summary>

```st
PROPERTY p_itfThThermOk
```

</details>

