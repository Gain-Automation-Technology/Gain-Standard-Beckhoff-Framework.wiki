

<div style="display: flex; gap: 12px; margin-bottom: 18px; flex-wrap: wrap;">
	<a href="GBL-library" style="background: #667eea; color: white; padding: 8px 18px; border-radius: 6px; text-decoration: none; font-weight: bold;">⬅️ Back to GBL Library</a>
	<a href="POUs-GBL.md" style="background: #764ba2; color: white; padding: 8px 18px; border-radius: 6px; text-decoration: none; font-weight: bold;">POUs (GBL)</a>
</div>

# FB_CM_MotorDol_Config (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Motor/CM_MotorDol/CM_MotorDol/_Config/FB_CM_MotorDol_Config.TcPOU](GBL/POUs/4_Control_Modules/Motor/CM_MotorDol/CM_MotorDol/_Config/FB_CM_MotorDol_Config.TcPOU)
## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)

## Class Diagram

```mermaid
classDiagram
    class FB_CM_MotorDol_Config {
        +m_Main() : FB_Base
        +p_itfAlmFeedbackFwd
        +p_itfAlmFeedbackRev
        +p_itfAlmThermal
        +p_itfFbForward
        +p_itfFbReverse
        +p_itfForward
        +p_itfReverse
        +p_itfStart
        +p_itfThThermOk
        +p_bCfgEnableReverse : FB_CM_MotorDol_Base_Config
        +p_tmCfgOutputStartDelay : FB_CM_MotorDol_Base_Config
        +p_tmCfgReversingDelay : FB_CM_MotorDol_Base_Config
        +p_tmCfgStartDelay : FB_CM_MotorDol_Base_Config
        +p_bCfgEnable : FB_CM_Base_Config
        +p_stCfgEventEntry : FB_CM_Base_Config
        +p_sInstancePath : FB_Base
    }

    class FB_CM_MotorDol_Base_Config {
    }

    FB_CM_MotorDol_Config --|> FB_CM_MotorDol_Base_Config : extends

    class ITF_CM_MotorDol_Config {
        <<interface>>
    }

    FB_CM_MotorDol_Config ..|> ITF_CM_MotorDol_Config : implements
```


## Total Members Overview

| Inherited from | Name | Type | Description |
|---------------|------|------|-------------|
| FB_CM_MotorDol_Config | p_itfAlmFeedbackFwd | Property |  |
| FB_CM_MotorDol_Config | p_itfAlmFeedbackRev | Property |  |
| FB_CM_MotorDol_Config | p_itfAlmThermal | Property |  |
| FB_CM_MotorDol_Config | p_itfFbForward | Property |  |
| FB_CM_MotorDol_Config | p_itfFbReverse | Property |  |
| FB_CM_MotorDol_Config | p_itfForward | Property |  |
| FB_CM_MotorDol_Config | p_itfReverse | Property |  |
| FB_CM_MotorDol_Config | p_itfStart | Property |  |
| FB_CM_MotorDol_Config | p_itfThThermOk | Property |  |
| FB_Base | m_Main | Method | Main method of the FB |
| FB_CM_MotorDol_Base_Config | p_bCfgEnableReverse | Property |  |
| FB_CM_MotorDol_Base_Config | p_tmCfgOutputStartDelay | Property |  |
| FB_CM_MotorDol_Base_Config | p_tmCfgReversingDelay | Property |  |
| FB_CM_MotorDol_Base_Config | p_tmCfgStartDelay | Property |  |
| FB_CM_Base_Config | p_bCfgEnable | Property |  |
| FB_CM_Base_Config | p_stCfgEventEntry | Property |  |
| FB_Base | p_sInstancePath | Property |  |

## Relationships

### Inheritance/Extension

- Extends: [FB_CM_MotorDol_Base_Config](FB_CM_MotorDol_Base_Config-%28POU%29-GBL)




## Methods

<details>
<summary><strong>m_Main <em>(inherited from FB_Base)</em></strong></summary>

Main method of the FB
</details>
