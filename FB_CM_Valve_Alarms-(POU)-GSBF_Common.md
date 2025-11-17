
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/4_Control_Modules/Valve/CM_Valve/_Alarms/FB_CM_Valve_Alarms.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Valve/CM_Valve/_Alarms/FB_CM_Valve_Alarms.TcPOU)

# FB_CM_Valve_Alarms (FUNCTION_BLOCK)

## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Locals](#locals)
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
| m_Main | Method |  | [FB_Base](FB_Base-%28POU%29-GSBF_Common) | Main method of the FB |
| [p_itfAlmFeedbackBothOn](ITF_AlarmHandler-%28ITF%29-GSBF_Common) | Property | ITF_AlarmHandler | FB_CM_Valve_Alarms | Get Alarm |
| [p_itfAlmFeedbackOff](ITF_AlarmHandler-%28ITF%29-GSBF_Common) | Property | ITF_AlarmHandler | FB_CM_Valve_Alarms | Get Alarm |
| [p_itfAlmFeedbackOn](ITF_AlarmHandler-%28ITF%29-GSBF_Common) | Property | ITF_AlarmHandler | FB_CM_Valve_Alarms | Get Alarm |
| p_sInstancePath | Property | T_MaxString | [FB_Base](FB_Base-%28POU%29-GSBF_Common) |  |

## Relationships

### Inheritance/Extension

- Extends: [FB_Base](FB_Base-%28POU%29-GSBF_Common)



## Locals

| Name | Type | Description |
| ---- | ---- | ----------- |
| `s_fbAlmFeedbackOn` | [FB_AlarmHandler](FB_AlarmHandler-%28POU%29-GSBF_Common) |  |
| `s_fbAlmFeedbackOff` | [FB_AlarmHandler](FB_AlarmHandler-%28POU%29-GSBF_Common) |  |
| `s_fbAlmFeedbackBothOn` | [FB_AlarmHandler](FB_AlarmHandler-%28POU%29-GSBF_Common) |  |


## Properties

| Name | Type | DataType | Description |
| ---- | ---- | ---------- | ----------- |
| `p_itfAlmFeedbackBothOn` | `ITF_AlarmHandler` | FB_CM_Valve_Alarms | Get Alarm |
| `p_itfAlmFeedbackOff` | `ITF_AlarmHandler` | FB_CM_Valve_Alarms | Get Alarm |
| `p_itfAlmFeedbackOn` | `ITF_AlarmHandler` | FB_CM_Valve_Alarms | Get Alarm |
| `p_sInstancePath` | `T_MaxString` | FB_Base |  |

## Methods

<details>
<summary><strong>m_Main <em>(inherited from <a href="FB_Base-%28POU%29-GSBF_Common">FB_Base</a>)</em></strong></summary>

Main method of the FB
</details>
