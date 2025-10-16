# FB_CM_Valve_Config (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Valve/CM_Valve/_Config/FB_CM_Valve_Config.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Valve/CM_Valve/_Config/FB_CM_Valve_Config.TcPOU)

## Contents

- [Class Diagram](#class-diagram)
- [Locals](#locals)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class FB_CM_Valve_Config {
        +m_AddHmi(): BOOL
        +p_itfCfgAlmFeedbackBothOn
        +p_itfCfgAlmFeedbackOff
        +p_itfCfgAlmFeedbackOn
    }

    class FB_CM_Valve_Base_Config {
    }

    FB_CM_Valve_Config --|> FB_CM_Valve_Base_Config : extends

    class ITF_CM_Valve_Config {
        <<interface>>
    }

    FB_CM_Valve_Config ..|> ITF_CM_Valve_Config : implements
```

## Relationships

### Inheritance/Extension

- Extends: [FB_CM_Valve_Base_Config](FB_CM_Valve_Base_Config-%28POU%29-GBL)
### Interfaces/Implements

- Implements: `ITF_CM_Valve_Config`

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_itfCfgAlmFeedbackOn` |`ITF_AlarmHandler_Config`| `` |  |
| `s_itfCfgAlmFeedbackOff` |`ITF_AlarmHandler_Config`| `` |  |
| `s_itfCfgAlmFeedbackBothOn` |`ITF_AlarmHandler_Config`| `` |  |
| `s_itfFeedbackOn` |`ITF_DigitalInput_Config`| `` | Number of digital inputs configs for the feedback of the valve when ON |
| `s_itfFeedbackOff` |`ITF_DigitalInput_Config`| `` | Number of digital inputs configs for the feedback of the valve when OFF |
| `s_itfVvOn` |`ITF_DigitalOutput_Config`| `` | output control direction ON |
| `s_itfVvOff` |`ITF_DigitalOutput_Config`| `` | output control direction OFF |


## Properties

<details>
<summary><strong>p_itfCfgAlmFeedbackBothOn</strong></summary>

```st
PROPERTY p_itfCfgAlmFeedbackBothOn
```

</details>

<details>
<summary><strong>p_itfCfgAlmFeedbackOff</strong></summary>

```st
PROPERTY p_itfCfgAlmFeedbackOff
```

</details>

<details>
<summary><strong>p_itfCfgAlmFeedbackOn</strong></summary>

```st
PROPERTY p_itfCfgAlmFeedbackOn
```

</details>

<details>
<summary><strong>p_ItfFeedbackOff</strong></summary>

```st
PROPERTY p_ItfFeedbackOff
```

</details>

<details>
<summary><strong>p_ItfFeedbackOn</strong></summary>

```st
PROPERTY p_ItfFeedbackOn
```

</details>

<details>
<summary><strong>p_itfVvOff</strong></summary>

```st
PROPERTY p_itfVvOff
```

</details>

<details>
<summary><strong>p_itfVvOn</strong></summary>

```st
PROPERTY p_itfVvOn
```

</details>

