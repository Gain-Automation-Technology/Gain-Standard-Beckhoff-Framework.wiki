
<div style="margin-bottom: 12px;">
	<a href="GBL-library" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Motor/CM_MotorDol/CM_MotorDol_Base/_Config/FB_CM_MotorDol_Base_Config.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Motor/CM_MotorDol/CM_MotorDol_Base/_Config/FB_CM_MotorDol_Base_Config.TcPOU)

# FB_CM_MotorDol_Base_Config (FUNCTION_BLOCK)

## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)

## Class Diagram

```mermaid
classDiagram
    class FB_CM_MotorDol_Base_Config {
        +m_Main() : FB_Base
        +p_bCfgEnableReverse
        +p_tmCfgOutputStartDelay
        +p_tmCfgReversingDelay
        +p_tmCfgStartDelay
        +p_bCfgEnable : FB_CM_Base_Config
        +p_stCfgEventEntry : FB_CM_Base_Config
        +p_sInstancePath : FB_Base
        +s_bCfgEnableReverse : BOOL
        +s_tmCfgOutputStartDelay : TIME
        +s_tmCfgReversingDelay : TIME
        +s_tmCfgStartDelay : TIME
    }

    class FB_CM_Base_Config {
    }

    FB_CM_MotorDol_Base_Config --|> FB_CM_Base_Config : extends

    class ITF_CM_MotorDol_Base_Config {
        <<interface>>
    }

    FB_CM_MotorDol_Base_Config ..|> ITF_CM_MotorDol_Base_Config : implements
```


## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
|------|------|----------|---------------|-------------|
| m_Main | Method |  | [FB_Base](FB_Base-%28POU%29-GBL) | Main method of the FB |
| p_bCfgEnable | Property | BOOL | [FB_CM_Base_Config](FB_CM_Base_Config-%28POU%29-GBL) | Get/Set configuration |
| p_bCfgEnableReverse | Property | BOOL | FB_CM_MotorDol_Base_Config | Get/Set configuration |
| p_sInstancePath | Property | T_MaxString | [FB_Base](FB_Base-%28POU%29-GBL) |  |
| p_stCfgEventEntry | Property | TcEventEntry | [FB_CM_Base_Config](FB_CM_Base_Config-%28POU%29-GBL) | Optional. Event entry |
| p_tmCfgOutputStartDelay | Property | TIME | FB_CM_MotorDol_Base_Config | Get/Set configuration |
| p_tmCfgReversingDelay | Property | TIME | FB_CM_MotorDol_Base_Config | Get/Set configuration |
| p_tmCfgStartDelay | Property | TIME | FB_CM_MotorDol_Base_Config | Get/Set configuration |

## Relationships

### Inheritance/Extension

- Extends: [FB_CM_Base_Config](FB_CM_Base_Config-%28POU%29-GBL)




## Methods

<details>
<summary><strong>m_Main <em>(inherited from <a href="FB_Base-%28POU%29-GBL">FB_Base</a>)</em></strong></summary>

Main method of the FB
</details>
