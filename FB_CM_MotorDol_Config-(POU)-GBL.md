
<div style="margin-bottom: 12px;">
	<a href="GBL-library" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Motor/CM_MotorDol/CM_MotorDol/_Config/FB_CM_MotorDol_Config.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Motor/CM_MotorDol/CM_MotorDol/_Config/FB_CM_MotorDol_Config.TcPOU)

# FB_CM_MotorDol_Config (FUNCTION_BLOCK)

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
        +s_itfThThermOk : ITF_DigitalInput_Config
        +s_itfFbForward : ITF_DigitalInput_Config
        +s_itfFbReverse : ITF_DigitalInput_Config
        +s_itfStart : ITF_DigitalOutput_Config
        +s_itfForward : ITF_DigitalOutput_Config
        +s_itfReverse : ITF_DigitalOutput_Config
        +s_itfAlmThermal : ITF_AlarmHandler_Config
        +s_itfAlmFeedbackFwd : ITF_AlarmHandler_Config
        +s_itfAlmFeedbackRev : ITF_AlarmHandler_Config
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

| Name | Type | DataType | Inherited from | Description |
|------|------|----------|---------------|-------------|
| m_Main | Method |  | FB_Base | Main method of the FB |
| p_bCfgEnable | Property |  | FB_CM_Base_Config | Get/Set configuration |
| p_bCfgEnableReverse | Property |  | FB_CM_MotorDol_Base_Config | Get/Set configuration |
| p_itfAlmFeedbackFwd | Property |  | FB_CM_MotorDol_Config | Get/Set configuration |
| p_itfAlmFeedbackRev | Property |  | FB_CM_MotorDol_Config | Get/Set configuration |
| p_itfAlmThermal | Property |  | FB_CM_MotorDol_Config | Get/Set configuration |
| p_itfFbForward | Property |  | FB_CM_MotorDol_Config | Get/Set configuration |
| p_itfFbReverse | Property |  | FB_CM_MotorDol_Config | Get/Set configuration |
| p_itfForward | Property |  | FB_CM_MotorDol_Config | Get/Set configuration |
| p_itfReverse | Property |  | FB_CM_MotorDol_Config | Get/Set configuration |
| p_itfStart | Property |  | FB_CM_MotorDol_Config | Get/Set configuration |
| p_itfThThermOk | Property |  | FB_CM_MotorDol_Config | Get/Set configuration |
| p_sInstancePath | Property | = &#39;call&#39;} | FB_Base |  |
| p_stCfgEventEntry | Property |  | FB_CM_Base_Config | Optional. Event entry |
| p_tmCfgOutputStartDelay | Property |  | FB_CM_MotorDol_Base_Config | Get/Set configuration |
| p_tmCfgReversingDelay | Property |  | FB_CM_MotorDol_Base_Config | Get/Set configuration |
| p_tmCfgStartDelay | Property |  | FB_CM_MotorDol_Base_Config | Get/Set configuration |

## Relationships

### Inheritance/Extension

- Extends: [FB_CM_MotorDol_Base_Config](FB_CM_MotorDol_Base_Config-%28POU%29-GBL)




## Methods

<details>
<summary><strong>m_Main <em>(inherited from FB_Base)</em></strong></summary>

Main method of the FB
</details>
