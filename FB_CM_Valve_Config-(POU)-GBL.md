

<div style="display: flex; gap: 12px; margin-bottom: 18px; flex-wrap: wrap;">
	<a href="GBL-library" style="background: #667eea; color: white; padding: 8px 18px; border-radius: 6px; text-decoration: none; font-weight: bold;">⬅️ Back to GBL Library</a>
	<a href="POUs-GBL.md" style="background: #764ba2; color: white; padding: 8px 18px; border-radius: 6px; text-decoration: none; font-weight: bold;">POUs (GBL)</a>
</div>

# FB_CM_Valve_Config (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Valve/CM_Valve/_Config/FB_CM_Valve_Config.TcPOU](GBL/POUs/4_Control_Modules/Valve/CM_Valve/_Config/FB_CM_Valve_Config.TcPOU)
## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)

## Class Diagram

```mermaid
classDiagram
    class FB_CM_Valve_Config {
        +m_Main() : FB_Base
        +p_itfCfgAlmFeedbackBothOn
        +p_itfCfgAlmFeedbackOff
        +p_itfCfgAlmFeedbackOn
        +p_ItfFeedbackOff
        +p_ItfFeedbackOn
        +p_itfVvOff
        +p_itfVvOn
        +p_bCfgBiStable : FB_CM_Valve_Base_Config
        +p_bCfgStateOnError : FB_CM_Valve_Base_Config
        +p_tmCfgBiStableDelay : FB_CM_Valve_Base_Config
        +p_bCfgEnable : FB_CM_Base_Config
        +p_stCfgEventEntry : FB_CM_Base_Config
        +p_sInstancePath : FB_Base
    }

    class FB_CM_Valve_Base_Config {
    }

    FB_CM_Valve_Config --|> FB_CM_Valve_Base_Config : extends

    class ITF_CM_Valve_Config {
        <<interface>>
    }

    FB_CM_Valve_Config ..|> ITF_CM_Valve_Config : implements
```


## Total Members Overview

| Inherited from | Name | Type | Description |
|---------------|------|------|-------------|
| FB_CM_Valve_Config | p_itfCfgAlmFeedbackBothOn | Property |  |
| FB_CM_Valve_Config | p_itfCfgAlmFeedbackOff | Property |  |
| FB_CM_Valve_Config | p_itfCfgAlmFeedbackOn | Property |  |
| FB_CM_Valve_Config | p_ItfFeedbackOff | Property |  |
| FB_CM_Valve_Config | p_ItfFeedbackOn | Property |  |
| FB_CM_Valve_Config | p_itfVvOff | Property |  |
| FB_CM_Valve_Config | p_itfVvOn | Property |  |
| FB_Base | m_Main | Method | Main method of the FB |
| FB_CM_Valve_Base_Config | p_bCfgBiStable | Property |  |
| FB_CM_Valve_Base_Config | p_bCfgStateOnError | Property |  |
| FB_CM_Valve_Base_Config | p_tmCfgBiStableDelay | Property |  |
| FB_CM_Base_Config | p_bCfgEnable | Property |  |
| FB_CM_Base_Config | p_stCfgEventEntry | Property |  |
| FB_Base | p_sInstancePath | Property |  |

## Relationships

### Inheritance/Extension

- Extends: [FB_CM_Valve_Base_Config](FB_CM_Valve_Base_Config-%28POU%29-GBL)




## Methods

<details>
<summary><strong>m_Main <em>(inherited from FB_Base)</em></strong></summary>

Main method of the FB
</details>
