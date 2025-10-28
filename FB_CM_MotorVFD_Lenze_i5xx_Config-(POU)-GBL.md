

<div style="display: flex; gap: 12px; margin-bottom: 18px; flex-wrap: wrap;">
	<a href="GBL-library" style="background: #667eea; color: white; padding: 8px 18px; border-radius: 6px; text-decoration: none; font-weight: bold;">⬅️ Back to GBL Library</a>
	<a href="POUs-GBL.md" style="background: #764ba2; color: white; padding: 8px 18px; border-radius: 6px; text-decoration: none; font-weight: bold;">POUs (GBL)</a>
</div>

# FB_CM_MotorVFD_Lenze_i5xx_Config (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Motor/CM_MotorVFD/CM_MotorVFD_Lenze_i5xx/_DUTs/FB_CM_MotorVFD_Lenze_i5xx_Config.TcPOU](GBL/POUs/4_Control_Modules/Motor/CM_MotorVFD/CM_MotorVFD_Lenze_i5xx/_DUTs/FB_CM_MotorVFD_Lenze_i5xx_Config.TcPOU)
## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)

## Class Diagram

```mermaid
classDiagram
    class FB_CM_MotorVFD_Lenze_i5xx_Config {
        +m_Main() : FB_Base
        +p_fCfgvelocityScaling_HmiMax
        +p_fCfgvelocityScaling_HmiMin
        +p_fCfgvelocityScaling_RpmMax
        +p_fCfgvelocityScaling_RpmMin
        +p_rastCfgDriveParameters
        +p_rastCfgMotorParameter
        +p_rstCfgAlmCommFault
        +p_rstCfgAlmDriveError
        +p_rstCfgAlmDriveInitFault
        +p_rstCfgAlmDriveNotReady
        +p_rstCfgAlmDriveWarning
        +p_rstCfgAlmParamRangeFault
        +p_rstCfgAlmParamReadFault
        +p_rstCfgAlmParamWriteFault
        +p_rstCfgAlmSlaveStateFault
        +p_tmCfgDriveStartUpTime
        +p_bCfgAlwReverse : FB_CM_MotorVFD_Base_Config
        +p_bCfgInvertRotation : FB_CM_MotorVFD_Base_Config
        +p_fCfgJogSpeed_Fast : FB_CM_MotorVFD_Base_Config
        +p_fCfgJogSpeed_Slow : FB_CM_MotorVFD_Base_Config
        +p_fCfgVelocityWindowSize : FB_CM_MotorVFD_Base_Config
        +p_rstCfgAlmInvalidVelocity : FB_CM_MotorVFD_Base_Config
        +p_rstCfgAlmReverseNotAllowed : FB_CM_MotorVFD_Base_Config
        +p_bCfgEnable : FB_CM_Base_Config
        +p_stCfgEventEntry : FB_CM_Base_Config
        +p_sInstancePath : FB_Base
    }

    class FB_CM_MotorVFD_Base_Config {
    }

    FB_CM_MotorVFD_Lenze_i5xx_Config --|> FB_CM_MotorVFD_Base_Config : extends

    class ITF_CM_MotorVFD_Lenze_i5xx_Config {
        <<interface>>
    }

    FB_CM_MotorVFD_Lenze_i5xx_Config ..|> ITF_CM_MotorVFD_Lenze_i5xx_Config : implements
```


## Total Members Overview

| Inherited from | Name | Type | Description |
|---------------|------|------|-------------|
| FB_CM_MotorVFD_Lenze_i5xx_Config | p_fCfgvelocityScaling_HmiMax | Property |  |
| FB_CM_MotorVFD_Lenze_i5xx_Config | p_fCfgvelocityScaling_HmiMin | Property |  |
| FB_CM_MotorVFD_Lenze_i5xx_Config | p_fCfgvelocityScaling_RpmMax | Property |  |
| FB_CM_MotorVFD_Lenze_i5xx_Config | p_fCfgvelocityScaling_RpmMin | Property |  |
| FB_CM_MotorVFD_Lenze_i5xx_Config | p_rastCfgDriveParameters | Property |  |
| FB_CM_MotorVFD_Lenze_i5xx_Config | p_rastCfgMotorParameter | Property |  |
| FB_CM_MotorVFD_Lenze_i5xx_Config | p_rstCfgAlmCommFault | Property |  |
| FB_CM_MotorVFD_Lenze_i5xx_Config | p_rstCfgAlmDriveError | Property |  |
| FB_CM_MotorVFD_Lenze_i5xx_Config | p_rstCfgAlmDriveInitFault | Property |  |
| FB_CM_MotorVFD_Lenze_i5xx_Config | p_rstCfgAlmDriveNotReady | Property |  |
| FB_CM_MotorVFD_Lenze_i5xx_Config | p_rstCfgAlmDriveWarning | Property |  |
| FB_CM_MotorVFD_Lenze_i5xx_Config | p_rstCfgAlmParamRangeFault | Property |  |
| FB_CM_MotorVFD_Lenze_i5xx_Config | p_rstCfgAlmParamReadFault | Property |  |
| FB_CM_MotorVFD_Lenze_i5xx_Config | p_rstCfgAlmParamWriteFault | Property |  |
| FB_CM_MotorVFD_Lenze_i5xx_Config | p_rstCfgAlmSlaveStateFault | Property |  |
| FB_CM_MotorVFD_Lenze_i5xx_Config | p_tmCfgDriveStartUpTime | Property |  |
| FB_Base | m_Main | Method | Main method of the FB |
| FB_CM_MotorVFD_Base_Config | p_bCfgAlwReverse | Property |  |
| FB_CM_MotorVFD_Base_Config | p_bCfgInvertRotation | Property |  |
| FB_CM_MotorVFD_Base_Config | p_fCfgJogSpeed_Fast | Property |  |
| FB_CM_MotorVFD_Base_Config | p_fCfgJogSpeed_Slow | Property |  |
| FB_CM_MotorVFD_Base_Config | p_fCfgVelocityWindowSize | Property |  |
| FB_CM_MotorVFD_Base_Config | p_rstCfgAlmInvalidVelocity | Property |  |
| FB_CM_MotorVFD_Base_Config | p_rstCfgAlmReverseNotAllowed | Property |  |
| FB_CM_Base_Config | p_bCfgEnable | Property |  |
| FB_CM_Base_Config | p_stCfgEventEntry | Property |  |
| FB_Base | p_sInstancePath | Property |  |

## Relationships

### Inheritance/Extension

- Extends: [FB_CM_MotorVFD_Base_Config](FB_CM_MotorVFD_Base_Config-%28POU%29-GBL)




## Methods

<details>
<summary><strong>m_Main <em>(inherited from FB_Base)</em></strong></summary>

Main method of the FB
</details>
