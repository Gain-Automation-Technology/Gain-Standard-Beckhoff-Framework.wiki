
<div style="margin-bottom: 12px;">
	<a href="GBL-library" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Motor/CM_MotorVFD/CM_MotorVFD_Base/_DUTs/FB_CM_MotorVFD_Base_Config.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Motor/CM_MotorVFD/CM_MotorVFD_Base/_DUTs/FB_CM_MotorVFD_Base_Config.TcPOU)

# FB_CM_MotorVFD_Base_Config (FUNCTION_BLOCK)

## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)

## Class Diagram

```mermaid
classDiagram
    class FB_CM_MotorVFD_Base_Config {
        +m_Main() : FB_Base
        +p_bCfgAlwReverse
        +p_bCfgInvertRotation
        +p_fCfgJogSpeed_Fast
        +p_fCfgJogSpeed_Slow
        +p_fCfgVelocityWindowSize
        +p_rstCfgAlmInvalidVelocity
        +p_rstCfgAlmReverseNotAllowed
        +p_bCfgEnable : FB_CM_Base_Config
        +p_stCfgEventEntry : FB_CM_Base_Config
        +p_sInstancePath : FB_Base
        +s_bCfgAlwReverse : BOOL
        +s_bCfgInvertRotation : BOOL
        +s_fCfgJogSpeed_Fast : LREAL
        +s_fCfgJogSpeed_Slow : LREAL
        +s_fCfgVelocityWindowSize : LREAL
        +s_stCfgAlmInvalidVelocity : ST_AlarmHandler_Config
        +s_stCfgAlmReverseNotAllowed : ST_AlarmHandler_Config
    }

    class FB_CM_Base_Config {
    }

    FB_CM_MotorVFD_Base_Config --|> FB_CM_Base_Config : extends
```


## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
|------|------|----------|---------------|-------------|
| m_Main | Method |  | [FB_Base](FB_Base-%28POU%29-GBL) | Main method of the FB |
| p_bCfgAlwReverse | Property | BOOL | FB_CM_MotorVFD_Base_Config |  |
| p_bCfgEnable | Property | BOOL | [FB_CM_Base_Config](FB_CM_Base_Config-%28POU%29-GBL) | Get/Set configuration |
| p_bCfgInvertRotation | Property | BOOL | FB_CM_MotorVFD_Base_Config |  |
| p_fCfgJogSpeed_Fast | Property | LREAL | FB_CM_MotorVFD_Base_Config |  |
| p_fCfgJogSpeed_Slow | Property | LREAL | FB_CM_MotorVFD_Base_Config |  |
| p_fCfgVelocityWindowSize | Property | LREAL | FB_CM_MotorVFD_Base_Config |  |
| p_rstCfgAlmInvalidVelocity | Property | REFERENCE TO ST_AlarmHandler_Config | FB_CM_MotorVFD_Base_Config |  |
| p_rstCfgAlmReverseNotAllowed | Property | REFERENCE TO ST_AlarmHandler_Config | FB_CM_MotorVFD_Base_Config |  |
| p_sInstancePath | Property | T_MaxString | [FB_Base](FB_Base-%28POU%29-GBL) |  |
| p_stCfgEventEntry | Property | TcEventEntry | [FB_CM_Base_Config](FB_CM_Base_Config-%28POU%29-GBL) | Optional. Event entry |

## Relationships

### Inheritance/Extension

- Extends: [FB_CM_Base_Config](FB_CM_Base_Config-%28POU%29-GBL)




## Methods

<details>
<summary><strong>m_Main <em>(inherited from <a href="FB_Base-%28POU%29-GBL">FB_Base</a>)</em></strong></summary>

Main method of the FB
</details>
