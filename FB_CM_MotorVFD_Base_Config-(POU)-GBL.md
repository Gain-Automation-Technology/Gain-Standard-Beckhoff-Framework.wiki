
<div style="margin-bottom: 12px;">
	<a href="../" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

# FB_CM_MotorVFD_Base_Config (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Motor/CM_MotorVFD/CM_MotorVFD_Base/_DUTs/FB_CM_MotorVFD_Base_Config.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Motor/CM_MotorVFD/CM_MotorVFD_Base/_DUTs/FB_CM_MotorVFD_Base_Config.TcPOU)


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
    }

    class FB_CM_Base_Config {
    }

    FB_CM_MotorVFD_Base_Config --|> FB_CM_Base_Config : extends
```


## Total Members Overview

| Inherited from | Name | Type | Description |
|---------------|------|------|-------------|
| FB_CM_MotorVFD_Base_Config | p_bCfgAlwReverse | Property |  |
| FB_CM_MotorVFD_Base_Config | p_bCfgInvertRotation | Property |  |
| FB_CM_MotorVFD_Base_Config | p_fCfgJogSpeed_Fast | Property |  |
| FB_CM_MotorVFD_Base_Config | p_fCfgJogSpeed_Slow | Property |  |
| FB_CM_MotorVFD_Base_Config | p_fCfgVelocityWindowSize | Property |  |
| FB_CM_MotorVFD_Base_Config | p_rstCfgAlmInvalidVelocity | Property |  |
| FB_CM_MotorVFD_Base_Config | p_rstCfgAlmReverseNotAllowed | Property |  |
| FB_Base | m_Main | Method | Main method of the FB |
| FB_CM_Base_Config | p_bCfgEnable | Property |  |
| FB_CM_Base_Config | p_stCfgEventEntry | Property |  |
| FB_Base | p_sInstancePath | Property |  |

## Relationships

### Inheritance/Extension

- Extends: [FB_CM_Base_Config](FB_CM_Base_Config-%28POU%29-GBL)
### Interfaces/Implements

- Implements: —



## Methods

<details>
<summary><strong>m_Main <em>(inherited from FB_Base)</em></strong></summary>

Main method of the FB

</details>

