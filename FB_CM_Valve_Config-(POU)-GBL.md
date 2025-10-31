
<div style="margin-bottom: 12px;">
	<a href="GBL-library" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Valve/CM_Valve/_Config/FB_CM_Valve_Config.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Valve/CM_Valve/_Config/FB_CM_Valve_Config.TcPOU)

# FB_CM_Valve_Config (FUNCTION_BLOCK)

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
        +s_itfCfgAlmFeedbackOn : ITF_AlarmHandler_Config
        +s_itfCfgAlmFeedbackOff : ITF_AlarmHandler_Config
        +s_itfCfgAlmFeedbackBothOn : ITF_AlarmHandler_Config
        +s_itfFeedbackOn : ITF_DigitalInput_Config
        +s_itfFeedbackOff : ITF_DigitalInput_Config
        +s_itfVvOn : ITF_DigitalOutput_Config
        +s_itfVvOff : ITF_DigitalOutput_Config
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

| Name | Type | DataType | Inherited from | Description |
|------|------|----------|---------------|-------------|
| m_Main | Method |  | FB_Base | Main method of the FB |
| p_ItfFeedbackOff | Property |  | FB_CM_Valve_Config | Get/Set configuration |
| p_ItfFeedbackOn | Property |  | FB_CM_Valve_Config | Get/Set configuration |
| p_bCfgBiStable | Property |  | FB_CM_Valve_Base_Config | Get/Set configuration |
| p_bCfgEnable | Property |  | FB_CM_Base_Config | Get/Set configuration |
| p_bCfgStateOnError | Property |  | FB_CM_Valve_Base_Config | Get/Set configuration |
| p_itfCfgAlmFeedbackBothOn | Property |  | FB_CM_Valve_Config | Get/Set configuration |
| p_itfCfgAlmFeedbackOff | Property |  | FB_CM_Valve_Config | Get/Set configuration |
| p_itfCfgAlmFeedbackOn | Property |  | FB_CM_Valve_Config | Get/Set configuration |
| p_itfVvOff | Property |  | FB_CM_Valve_Config | Get/Set configuration |
| p_itfVvOn | Property |  | FB_CM_Valve_Config | Get/Set configuration |
| p_sInstancePath | Property | = &#39;call&#39;} | FB_Base |  |
| p_stCfgEventEntry | Property |  | FB_CM_Base_Config | Optional. Event entry |
| p_tmCfgBiStableDelay | Property |  | FB_CM_Valve_Base_Config | Get/Set configuration |

## Relationships

### Inheritance/Extension

- Extends: [FB_CM_Valve_Base_Config](FB_CM_Valve_Base_Config-%28POU%29-GBL)




## Methods

<details>
<summary><strong>m_Main <em>(inherited from FB_Base)</em></strong></summary>

Main method of the FB
</details>
