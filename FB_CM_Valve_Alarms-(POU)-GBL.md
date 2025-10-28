

<div style="display: flex; gap: 12px; margin-bottom: 18px; flex-wrap: wrap;">
	<a href="GBL-library" style="background: #667eea; color: white; padding: 8px 18px; border-radius: 6px; text-decoration: none; font-weight: bold;">⬅️ Back to GBL Library</a>
	<a href="POUs-GBL.md" style="background: #764ba2; color: white; padding: 8px 18px; border-radius: 6px; text-decoration: none; font-weight: bold;">POUs (GBL)</a>
</div>

# FB_CM_Valve_Alarms (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Valve/CM_Valve/_Alarms/FB_CM_Valve_Alarms.TcPOU](GBL/POUs/4_Control_Modules/Valve/CM_Valve/_Alarms/FB_CM_Valve_Alarms.TcPOU)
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

| Inherited from | Name | Type | Description |
|---------------|------|------|-------------|
| FB_CM_Valve_Alarms | p_itfAlmFeedbackBothOn | Property |  |
| FB_CM_Valve_Alarms | p_itfAlmFeedbackOff | Property |  |
| FB_CM_Valve_Alarms | p_itfAlmFeedbackOn | Property |  |
| FB_Base | m_Main | Method | Main method of the FB |
| FB_Base | p_sInstancePath | Property |  |

## Relationships

### Inheritance/Extension

- Extends: [FB_Base](FB_Base-%28POU%29-GBL)




## Methods

<details>
<summary><strong>m_Main <em>(inherited from FB_Base)</em></strong></summary>

Main method of the FB
</details>
