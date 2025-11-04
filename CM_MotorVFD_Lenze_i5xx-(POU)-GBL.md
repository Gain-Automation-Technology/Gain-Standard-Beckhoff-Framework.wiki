
<div style="margin-bottom: 12px;">
	<a href="GBL-library" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Motor/CM_MotorVFD/CM_MotorVFD_Lenze_i5xx/CM_MotorVFD_Lenze_i5xx.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Motor/CM_MotorVFD/CM_MotorVFD_Lenze_i5xx/CM_MotorVFD_Lenze_i5xx.TcPOU)

# CM_MotorVFD_Lenze_i5xx (FUNCTION_BLOCK)

## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Methods](#methods)
## Class Diagram

```mermaid
classDiagram
    class CM_MotorVFD_Lenze_i5xx {
        +m_Jog()
        +m_ReadParameters()
        +m_StartFwd()
        +m_StartRev()
        +m_WriteParameters()
        +m_Main() : CM_MotorVFD_Base
        +m_Stop() : CM_MotorVFD_Base
        +p_bStaReady
        +p_itfConfig
        +p_itfStatistics
        +p_bStaMovingFwd : CM_MotorVFD_Base
        +p_bStaMovingRev : CM_MotorVFD_Base
        +p_bStaRunAtVelocity : CM_MotorVFD_Base
        +p_bStaStandstill : CM_MotorVFD_Base
        +p_fStaActSpeed : CM_MotorVFD_Base
        +s_itfConfig : ITF_CM_MotorVFD_Lenze_i5xx_Config
        +s_fbConfig : FB_CM_MotorVFD_Lenze_i5xx_Config
        +s_stDeviceState : ST_EcSlaveState
        +s_tonCommTimeout : TON
        +s_bStaCommOk : BOOL
        +s_bStaDriveInitDone : BOOL
        +s_bStaSlaveStateFault : BOOL
        +s_nActSlaveStateFault_ID : UDINT
        +s_nIndex : INT
        +s_fbVelocityScaling : FB_Scale
        +s_bStaReady : BOOL
        +s_bStaDriveError : BOOL
        +s_bStaDriveWarning : BOOL
        +s_bStaDriveReady : BOOL
        +s_bStaDriveEnabled : BOOL
        +s_bStaQuickStopActive : BOOL
        +s_bStaSafeTorqueOff : BOOL
        +s_bCmdEnableDrive : BOOL
        +s_bCmdResetDrive : BOOL
        +s_itfStatistics : ITF_CM_MotorVFD_Lenze_i5xx_Statistics
        +s_fbStatistics : FB_CM_MotorVFD_Lenze_i5xx_Statistics
        +s_fbAlmDriveError : FB_AlarmHandler
        +s_fbAlmDriveWarning : FB_AlarmHandler
        +s_fbAlmCommFault : FB_AlarmHandler
        +s_fbAlmSlaveStateFault : FB_AlarmHandler
        +s_fbAlmDriveInitFault : FB_AlarmHandler
        +s_fbAlmParamReadFault : FB_AlarmHandler
        +s_fbAlmParamWriteFault : FB_AlarmHandler
        +s_fbAlmParamRangeFault : FB_AlarmHandler
        +s_fbAlmDriveNotReady : FB_AlarmHandler
    }

    class CM_MotorVFD_Base {
    }

    CM_MotorVFD_Lenze_i5xx --|> CM_MotorVFD_Base : extends

    class ITF_CM_MotorVFD_Lenze_i5xx {
        <<interface>>
    }

    CM_MotorVFD_Lenze_i5xx ..|> ITF_CM_MotorVFD_Lenze_i5xx : implements
```


## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
|------|------|----------|---------------|-------------|
| m_Jog | Method |  | CM_MotorVFD_Lenze_i5xx | Method to jog the motor, should be actively called to keep jogging. Stops immediately when no longer called.  Returns TRUE if motor is running at wanted speed AND in the wanted direction |
| m_Main | Method |  | [CM_MotorVFD_Base](CM_MotorVFD_Base-%28POU%29-GBL) | Main method of the FB |
| m_ReadParameters | Method |  | CM_MotorVFD_Lenze_i5xx | Method to retrieve all configured servicedata parameters from inverter.  Items will be saved in rDrivePar. Returns TRUE if parameters are read. |
| m_StartFwd | Method |  | CM_MotorVFD_Lenze_i5xx | Method to move the motor. Call once to start, use M_Halt to stop. Returns TRUE if motor is running at wanted speed AND in the wanted direction (Forward). |
| m_StartRev | Method |  | CM_MotorVFD_Lenze_i5xx | Method to, if allowed, reverse the motor. Call once to start, use M_Halt to stop. Returns TRUE if motor is running AT wanted speed AND in the wanted direction (Reverse). |
| m_Stop | Method |  | [CM_MotorVFD_Base](CM_MotorVFD_Base-%28POU%29-GBL) | Method to stop the motor, enables brake and returns true when velocity is zero. Returns TRUE if motorspeed is equal to zero. |
| m_WriteParameters | Method |  | CM_MotorVFD_Lenze_i5xx | Method to Load all configured servicedata parameters to the inverter and give the command to store them.  Items will be retrieved FROM stServiceData.astParameter[x].rLocalPar. Returns TRUE if parameters are written or has failed to write all parameters. |
| p_bStaMovingFwd | Property | BOOL | [CM_MotorVFD_Base](CM_MotorVFD_Base-%28POU%29-GBL) | Get a BOOLEAN indicating whether the motor is moving forward or not |
| p_bStaMovingRev | Property | BOOL | [CM_MotorVFD_Base](CM_MotorVFD_Base-%28POU%29-GBL) | Get a BOOLEAN indicating whether the motor is moving in reverse or not |
| p_bStaReady | Property | BOOL | CM_MotorVFD_Lenze_i5xx | Get a BOOLEAN indicating whether the motor is ready or not |
| p_bStaRunAtVelocity | Property | BOOL | [CM_MotorVFD_Base](CM_MotorVFD_Base-%28POU%29-GBL) | Property that returns BOOL whether the motor runs at commanded velocity |
| p_bStaStandstill | Property | BOOL | [CM_MotorVFD_Base](CM_MotorVFD_Base-%28POU%29-GBL) | Get a BOOLEAN indicating whether the motor is in standstill or not |
| p_fStaActSpeed | Property | LREAL | [CM_MotorVFD_Base](CM_MotorVFD_Base-%28POU%29-GBL) | Property that returns LREAL with the actual speed of the motor |
| [p_itfConfig](ITF_CM_MotorVFD_Lenze_i5xx_Config-%28ITF%29-GBL) | Property | ITF_CM_MotorVFD_Lenze_i5xx_Config | CM_MotorVFD_Lenze_i5xx | Gets the interface to the configuration |
| [p_itfStatistics](ITF_CM_MotorVFD_Lenze_i5xx_Statistics-%28ITF%29-GBL) | Property | ITF_CM_MotorVFD_Lenze_i5xx_Statistics | CM_MotorVFD_Lenze_i5xx | Gets the interface to the Statistics |

## Relationships

### Inheritance/Extension

- Extends: [CM_MotorVFD_Base](CM_MotorVFD_Base-%28POU%29-GBL)




## Methods

<details>
<summary><strong>m_Jog</strong></summary>

Method to jog the motor, should be actively called to keep jogging.
Stops immediately when no longer called. 
Returns TRUE if motor is running at wanted speed AND in the wanted direction
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdFast` | `BOOL` | INPUT |  |
| `i_bCmdReverse` | `BOOL` | INPUT |  |
</details>
<details>
<summary><strong>m_ReadParameters</strong></summary>

Method to retrieve all configured servicedata parameters from inverter. 
Items will be saved in rDrivePar.
Returns TRUE if parameters are read.
</details>
<details>
<summary><strong>m_StartFwd</strong></summary>

Method to move the motor. Call once to start, use M_Halt to stop.
Returns TRUE if motor is running at wanted speed AND in the wanted direction (Forward).
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_fCfgSpeed` | `LREAL` | INPUT |  |
</details>
<details>
<summary><strong>m_StartRev</strong></summary>

Method to, if allowed, reverse the motor. Call once to start, use M_Halt to stop.
Returns TRUE if motor is running AT wanted speed AND in the wanted direction (Reverse).
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_fCfgSpeed` | `LREAL` | INPUT |  |
</details>
<details>
<summary><strong>m_WriteParameters</strong></summary>

Method to Load all configured servicedata parameters to the inverter and give the command to store them. 
Items will be retrieved FROM stServiceData.astParameter[x].rLocalPar.
Returns TRUE if parameters are written or has failed to write all parameters.
</details>
<details>
<summary><strong>m_Main <em>(inherited from <a href="CM_MotorVFD_Base-%28POU%29-GBL">CM_MotorVFD_Base</a>)</em></strong></summary>

Main method of the FB
</details>
<details>
<summary><strong>m_Stop <em>(inherited from <a href="CM_MotorVFD_Base-%28POU%29-GBL">CM_MotorVFD_Base</a>)</em></strong></summary>

Method to stop the motor, enables brake and returns true when velocity is zero.
Returns TRUE if motorspeed is equal to zero.
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCfgQuickStop` | `BOOL` | INPUT |  |
</details>
