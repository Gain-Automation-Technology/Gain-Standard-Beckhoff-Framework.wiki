
<div style="margin-bottom: 12px;">
	<a href="GBL-library" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Valve/CM_Valve/_Alarms/FB_CM_Valve_Alarms.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Valve/CM_Valve/_Alarms/FB_CM_Valve_Alarms.TcPOU)

# FB_CM_Valve_Alarms (FUNCTION_BLOCK)

## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)

## Class Diagram

```mermaid
classDiagram
    class FB_CM_Valve_Alarms {
        +m_Main() : FB_Base
        +p_itfAlmFeedbackBothOn
        +p_itfAlmFeedbackOff
        +p_itfAlmFeedbackOn
        +p_sInstancePath : FB_Base
        +s_fbAlmFeedbackOn : FB_AlarmHandler
        +s_fbAlmFeedbackOff : FB_AlarmHandler
        +s_fbAlmFeedbackBothOn : FB_AlarmHandler
    }

    class FB_Base {
    }

    FB_CM_Valve_Alarms --|> FB_Base : extends

    class ITF_CM_Valve_Alarms {
        <<interface>>
    }

    FB_CM_Valve_Alarms ..|> ITF_CM_Valve_Alarms : implements
```


## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
|------|------|----------|---------------|-------------|
| m_Main | Method |  | [FB_Base](FB_Base-%28POU%29-GBL) | Main method of the FB |
| [p_itfAlmFeedbackBothOn](ITF_AlarmHandler-%28ITF%29-GBL) | Property | ITF_AlarmHandler | FB_CM_Valve_Alarms | Get Alarm |
| [p_itfAlmFeedbackOff](ITF_AlarmHandler-%28ITF%29-GBL) | Property | ITF_AlarmHandler | FB_CM_Valve_Alarms | Get Alarm |
| [p_itfAlmFeedbackOn](ITF_AlarmHandler-%28ITF%29-GBL) | Property | ITF_AlarmHandler | FB_CM_Valve_Alarms | Get Alarm |
| p_sInstancePath | Property | T_MaxString | [FB_Base](FB_Base-%28POU%29-GBL) |  |

## Relationships

### Inheritance/Extension

- Extends: [FB_Base](FB_Base-%28POU%29-GBL)




## Methods

<details>
<summary><strong>m_Main <em>(inherited from <a href="FB_Base-%28POU%29-GBL">FB_Base</a>)</em></strong></summary>

Main method of the FB
</details>
