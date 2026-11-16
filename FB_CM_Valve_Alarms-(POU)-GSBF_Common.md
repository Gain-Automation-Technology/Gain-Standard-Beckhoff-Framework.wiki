
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/4_Control_Modules/Valve/CM_Valve/_Alarms/FB_CM_Valve_Alarms.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Valve/CM_Valve/_Alarms/FB_CM_Valve_Alarms.TcPOU)


# FB_CM_Valve_Alarms (FUNCTION_BLOCK)




## Contents

- [Class Diagram](#class-diagram)
- [Properties](#properties)
- [Methods](#methods)


## Class Diagram
```mermaid
classDiagram
    class FB_CM_Valve_Alarms {
        +p_itfAlmFeedbackBothOn : ITF_AlarmHandler
        +p_itfAlmFeedbackOff : ITF_AlarmHandler
        +p_itfAlmFeedbackOn : ITF_AlarmHandler
        +p_sInstancePath : T_MaxString [FB_Base]
        +m_Main() [FB_Base]
    }

    class FB_Base {
    }

    FB_CM_Valve_Alarms --|> FB_Base : extends

    class ITF_CM_Valve_Alarms {
        <<interface>>
    }

    FB_CM_Valve_Alarms ..|> ITF_CM_Valve_Alarms : implements
```












## Properties
| Name | Type | Inherited From | Description |
| ---- | ---- | ---------- | ----------- |
| `p_itfAlmFeedbackBothOn` | `ITF_AlarmHandler` |  | Get Alarm |
| `p_itfAlmFeedbackOff` | `ITF_AlarmHandler` |  | Get Alarm |
| `p_itfAlmFeedbackOn` | `ITF_AlarmHandler` |  | Get Alarm |
| `p_sInstancePath` | `T_MaxString` | FB_Base | Instance path of this FB. |

## Methods
<details>
<summary><strong>m_Main <em>(inherited from <a href="FB_Base-%28POU%29-GSBF_Common">FB_Base</a>)</em></strong></summary>

Main method of the FB
</details>
