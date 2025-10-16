
<div style="margin-bottom: 12px;">
	<a href="../" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

# FB_CM_Valve_Alarms (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Valve/CM_Valve/_Alarms/FB_CM_Valve_Alarms.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Valve/CM_Valve/_Alarms/FB_CM_Valve_Alarms.TcPOU)

## Contents

- [Class Diagram](#class-diagram)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class FB_CM_Valve_Alarms {
        +m_AddHmi(): BOOL
        +p_itfAlmFeedbackBothOn
        +p_itfAlmFeedbackOff
        +p_itfAlmFeedbackOn
    }

    class FB_Base {
    }

    FB_CM_Valve_Alarms --|> FB_Base : extends

    class ITF_CM_Valve_Alarms {
        <<interface>>
    }

    FB_CM_Valve_Alarms ..|> ITF_CM_Valve_Alarms : implements
```

## Relationships

### Inheritance/Extension

- Extends: [FB_Base](FB_Base-%28POU%29-GBL)
### Interfaces/Implements

- Implements: `ITF_CM_Valve_Alarms`


## Properties

<details>
<summary><strong>p_itfAlmFeedbackBothOn</strong></summary>

```st
PROPERTY p_itfAlmFeedbackBothOn
```

</details>

<details>
<summary><strong>p_itfAlmFeedbackOff</strong></summary>

```st
PROPERTY p_itfAlmFeedbackOff
```

</details>

<details>
<summary><strong>p_itfAlmFeedbackOn</strong></summary>

```st
PROPERTY p_itfAlmFeedbackOn
```

</details>

