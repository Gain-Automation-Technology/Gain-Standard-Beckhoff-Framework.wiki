
<div style="margin-bottom: 12px;">
	<a href="GBL-library" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Motor/CM_MotorVFD/CM_MotorVFD_Base/CM_MotorVFD_Base.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Motor/CM_MotorVFD/CM_MotorVFD_Base/CM_MotorVFD_Base.TcPOU)

# CM_MotorVFD_Base (FUNCTION_BLOCK)

## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Methods](#methods)
## Class Diagram

```mermaid
classDiagram
    class CM_MotorVFD_Base {
        +m_Jog()
        +m_Main()
        +m_StartFwd()
        +m_StartRev()
        +m_Stop()
        +p_bStaMovingFwd
        +p_bStaMovingRev
        +p_bStaRunAtVelocity
        +p_bStaStandstill
        +p_fStaActSpeed
        +s_itfConfig_Base : ITF_CM_MotorVFD_Base_Config
        +s_fbConfig_Base : FB_CM_MotorVFD_Base_Config
        +s_bStaMovingFwd : BOOL
        +s_bStaMovingRev : BOOL
        +s_bStaRunAtVelocity : BOOL
        +s_bStaStandstill : BOOL
        +s_bStaReversedDirection : BOOL
        +s_fActSpeed : LREAL
        +s_fActVelocity : LREAL
        +s_bCmdQuickStop : BOOL
        +s_bCmdRun : BOOL
        +s_bCmdJog : BOOL
        +s_bCmdReverseDirection : BOOL
        +s_fCmdSpeed : LREAL
        +s_fCmdVelocity : LREAL
        +s_itfStatistics_Base : ITF_CM_MotorVFD_Base_Statistics
        +s_fbStatistics_Base : FB_CM_MotorVFD_Base_Statistics
        +s_fbAlmReverseNotAllowed : FB_AlarmHandler
        +s_fbAlmInvalidVelocity : FB_AlarmHandler
    }

    class FB_CM_MotorDOL_Base {
    }

    CM_MotorVFD_Base --|> FB_CM_MotorDOL_Base : extends

    class ITF_CM_MotorVFD_Base {
        <<interface>>
    }

    CM_MotorVFD_Base ..|> ITF_CM_MotorVFD_Base : implements
```


## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
|------|------|----------|---------------|-------------|
| m_Jog | Method |  | CM_MotorVFD_Base | Method to jog the motor, should be actively called to keep jogging. Stops immediately when no longer called.  Returns TRUE if motor is running at wanted speed AND in the wanted direction |
| m_Main | Method |  | CM_MotorVFD_Base | Main method of the FB |
| m_StartFwd | Method |  | CM_MotorVFD_Base | Method to move the motor. Call once to start, use m_Stop to stop. Returns TRUE if motor is running at wanted speed AND in the wanted direction (Forward). |
| m_StartRev | Method |  | CM_MotorVFD_Base | Method to, if allowed, reverse the motor. Call once to start, use m_Stop to stop. Returns TRUE if motor is running AT wanted speed AND in the wanted direction (Reverse). |
| m_Stop | Method |  | CM_MotorVFD_Base | Method to stop the motor, enables brake and returns true when velocity is zero. Returns TRUE if motorspeed is equal to zero. |
| p_bStaMovingFwd | Property | BOOL | CM_MotorVFD_Base | Get a BOOLEAN indicating whether the motor is moving forward or not |
| p_bStaMovingRev | Property | BOOL | CM_MotorVFD_Base | Get a BOOLEAN indicating whether the motor is moving in reverse or not |
| p_bStaRunAtVelocity | Property | BOOL | CM_MotorVFD_Base | Property that returns BOOL whether the motor runs at commanded velocity |
| p_bStaStandstill | Property | BOOL | CM_MotorVFD_Base | Get a BOOLEAN indicating whether the motor is in standstill or not |
| p_fStaActSpeed | Property | LREAL | CM_MotorVFD_Base | Property that returns LREAL with the actual speed of the motor |

## Relationships

### Inheritance/Extension

- Extends: `FB_CM_MotorDOL_Base`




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
<summary><strong>m_Main</strong></summary>

Main method of the FB
</details>
<details>
<summary><strong>m_StartFwd</strong></summary>

Method to move the motor. Call once to start, use m_Stop to stop.
Returns TRUE if motor is running at wanted speed AND in the wanted direction (Forward).
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_fCfgSpeed` | `LREAL` | INPUT |  |
</details>
<details>
<summary><strong>m_StartRev</strong></summary>

Method to, if allowed, reverse the motor. Call once to start, use m_Stop to stop.
Returns TRUE if motor is running AT wanted speed AND in the wanted direction (Reverse).
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_fCfgSpeed` | `LREAL` | INPUT |  |
</details>
<details>
<summary><strong>m_Stop</strong></summary>

Method to stop the motor, enables brake and returns true when velocity is zero.
Returns TRUE if motorspeed is equal to zero.
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCfgQuickStop` | `BOOL` | INPUT |  |
</details>
