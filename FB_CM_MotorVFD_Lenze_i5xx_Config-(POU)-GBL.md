
<div style="margin-bottom: 12px;">
	<a href="GBL-library" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Motor/CM_MotorVFD/CM_MotorVFD_Lenze_i5xx/_DUTs/FB_CM_MotorVFD_Lenze_i5xx_Config.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Motor/CM_MotorVFD/CM_MotorVFD_Lenze_i5xx/_DUTs/FB_CM_MotorVFD_Lenze_i5xx_Config.TcPOU)

# FB_CM_MotorVFD_Lenze_i5xx_Config (FUNCTION_BLOCK)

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
        +s_stCfgAlmDriveError : ST_AlarmHandler_Config
        +s_stCfgAlmDriveWarning : ST_AlarmHandler_Config
        +s_stCfgAlmCommFault : ST_AlarmHandler_Config
        +s_stCfgAlmSlaveStateFault : ST_AlarmHandler_Config
        +s_stCfgAlmDriveInitFault : ST_AlarmHandler_Config
        +s_stCfgAlmParamReadFault : ST_AlarmHandler_Config
        +s_stCfgAlmParamWriteFault : ST_AlarmHandler_Config
        +s_stCfgAlmParamRangeFault : ST_AlarmHandler_Config
        +s_stCfgAlmDriveNotReady : ST_AlarmHandler_Config
        +s_fCfgvelocityScaling_RpmMax : LREAL
        +s_fCfgvelocityScaling_RpmMin : LREAL
        +s_fCfgvelocityScaling_HmiMax : LREAL
        +s_fCfgvelocityScaling_HmiMin : LREAL
        +s_tmCfgDriveStartUpTime : TIME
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

| Name | Type | DataType | Inherited from | Description |
|------|------|----------|---------------|-------------|
| m_Main | Method |  | [FB_Base](FB_Base-%28POU%29-GBL) | Main method of the FB |
| p_bCfgAlwReverse | Property | BOOL | [FB_CM_MotorVFD_Base_Config](FB_CM_MotorVFD_Base_Config-%28POU%29-GBL) |  |
| p_bCfgEnable | Property | BOOL | [FB_CM_Base_Config](FB_CM_Base_Config-%28POU%29-GBL) | Get/Set configuration |
| p_bCfgInvertRotation | Property | BOOL | [FB_CM_MotorVFD_Base_Config](FB_CM_MotorVFD_Base_Config-%28POU%29-GBL) |  |
| p_fCfgJogSpeed_Fast | Property | LREAL | [FB_CM_MotorVFD_Base_Config](FB_CM_MotorVFD_Base_Config-%28POU%29-GBL) |  |
| p_fCfgJogSpeed_Slow | Property | LREAL | [FB_CM_MotorVFD_Base_Config](FB_CM_MotorVFD_Base_Config-%28POU%29-GBL) |  |
| p_fCfgVelocityWindowSize | Property | LREAL | [FB_CM_MotorVFD_Base_Config](FB_CM_MotorVFD_Base_Config-%28POU%29-GBL) |  |
| p_fCfgvelocityScaling_HmiMax | Property | LREAL | FB_CM_MotorVFD_Lenze_i5xx_Config |  |
| p_fCfgvelocityScaling_HmiMin | Property | LREAL | FB_CM_MotorVFD_Lenze_i5xx_Config |  |
| p_fCfgvelocityScaling_RpmMax | Property | LREAL | FB_CM_MotorVFD_Lenze_i5xx_Config |  |
| p_fCfgvelocityScaling_RpmMin | Property | LREAL | FB_CM_MotorVFD_Lenze_i5xx_Config |  |
| [p_rastCfgDriveParameters](ST_CM_MotorVFD_Lenze_i5xx_CoE_ServiceDataObject-%28DUT%29-GBL) | Property | REFERENCE TO ARRAY[0..Param_Machine.c_nCmMotorVfdLenzeI5xx_NrOfDriveParams - 1] OF ST_CM_MotorVFD_Lenze_i5xx_CoE_ServiceDataObject | FB_CM_MotorVFD_Lenze_i5xx_Config |  |
| [p_rastCfgMotorParameter](ST_CM_MotorVFD_Lenze_i5xx_Parameter-%28DUT%29-GBL) | Property | REFERENCE TO ARRAY[0..Param_Machine.c_nCmMotorVfdLenzeI5xx_NrOfMotorParams - 1] OF ST_CM_MotorVFD_Lenze_i5xx_Parameter | FB_CM_MotorVFD_Lenze_i5xx_Config |  |
| p_rstCfgAlmCommFault | Property | REFERENCE TO ST_AlarmHandler_Config | FB_CM_MotorVFD_Lenze_i5xx_Config |  |
| p_rstCfgAlmDriveError | Property | REFERENCE TO ST_AlarmHandler_Config | FB_CM_MotorVFD_Lenze_i5xx_Config |  |
| p_rstCfgAlmDriveInitFault | Property | REFERENCE TO ST_AlarmHandler_Config | FB_CM_MotorVFD_Lenze_i5xx_Config |  |
| p_rstCfgAlmDriveNotReady | Property | REFERENCE TO ST_AlarmHandler_Config | FB_CM_MotorVFD_Lenze_i5xx_Config |  |
| p_rstCfgAlmDriveWarning | Property | REFERENCE TO ST_AlarmHandler_Config | FB_CM_MotorVFD_Lenze_i5xx_Config |  |
| p_rstCfgAlmInvalidVelocity | Property | REFERENCE TO ST_AlarmHandler_Config | [FB_CM_MotorVFD_Base_Config](FB_CM_MotorVFD_Base_Config-%28POU%29-GBL) |  |
| p_rstCfgAlmParamRangeFault | Property | REFERENCE TO ST_AlarmHandler_Config | FB_CM_MotorVFD_Lenze_i5xx_Config |  |
| p_rstCfgAlmParamReadFault | Property | REFERENCE TO ST_AlarmHandler_Config | FB_CM_MotorVFD_Lenze_i5xx_Config |  |
| p_rstCfgAlmParamWriteFault | Property | REFERENCE TO ST_AlarmHandler_Config | FB_CM_MotorVFD_Lenze_i5xx_Config |  |
| p_rstCfgAlmReverseNotAllowed | Property | REFERENCE TO ST_AlarmHandler_Config | [FB_CM_MotorVFD_Base_Config](FB_CM_MotorVFD_Base_Config-%28POU%29-GBL) |  |
| p_rstCfgAlmSlaveStateFault | Property | REFERENCE TO ST_AlarmHandler_Config | FB_CM_MotorVFD_Lenze_i5xx_Config |  |
| p_sInstancePath | Property | T_MaxString | [FB_Base](FB_Base-%28POU%29-GBL) |  |
| p_stCfgEventEntry | Property | TcEventEntry | [FB_CM_Base_Config](FB_CM_Base_Config-%28POU%29-GBL) | Optional. Event entry |
| p_tmCfgDriveStartUpTime | Property | TIME | FB_CM_MotorVFD_Lenze_i5xx_Config |  |

## Relationships

### Inheritance/Extension

- Extends: [FB_CM_MotorVFD_Base_Config](FB_CM_MotorVFD_Base_Config-%28POU%29-GBL)




## Methods

<details>
<summary><strong>m_Main <em>(inherited from <a href="FB_Base-%28POU%29-GBL">FB_Base</a>)</em></strong></summary>

Main method of the FB
</details>
