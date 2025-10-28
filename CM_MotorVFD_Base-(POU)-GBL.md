

<div style="display: flex; gap: 12px; margin-bottom: 18px; flex-wrap: wrap;">
	<a href="GBL-library" style="background: #667eea; color: white; padding: 8px 18px; border-radius: 6px; text-decoration: none; font-weight: bold;">⬅️ Back to GBL Library</a>
	<a href="POUs-GBL.md" style="background: #764ba2; color: white; padding: 8px 18px; border-radius: 6px; text-decoration: none; font-weight: bold;">POUs (GBL)</a>
</div>

# CM_MotorVFD_Base (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Motor/CM_MotorVFD/CM_MotorVFD_Base/CM_MotorVFD_Base.TcPOU](GBL/POUs/4_Control_Modules/Motor/CM_MotorVFD/CM_MotorVFD_Base/CM_MotorVFD_Base.TcPOU)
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

| Inherited from | Name | Type | Description |
|---------------|------|------|-------------|
| CM_MotorVFD_Base | m_Jog | Method | Method to jog the motor, should be actively called to keep jogging. Stops immediately when no longer called.  Returns TRUE if motor is running at wanted speed AND in the wanted direction |
| CM_MotorVFD_Base | m_Main | Method | Main method of the FB |
| CM_MotorVFD_Base | m_StartFwd | Method | Method to move the motor. Call once to start, use m_Stop to stop. Returns TRUE if motor is running at wanted speed AND in the wanted direction (Forward). |
| CM_MotorVFD_Base | m_StartRev | Method | Method to, if allowed, reverse the motor. Call once to start, use m_Stop to stop. Returns TRUE if motor is running AT wanted speed AND in the wanted direction (Reverse). |
| CM_MotorVFD_Base | m_Stop | Method | Method to stop the motor, enables brake and returns true when velocity is zero. Returns TRUE if motorspeed is equal to zero. |
| CM_MotorVFD_Base | p_bStaMovingFwd | Property |  |
| CM_MotorVFD_Base | p_bStaMovingRev | Property |  |
| CM_MotorVFD_Base | p_bStaRunAtVelocity | Property |  |
| CM_MotorVFD_Base | p_bStaStandstill | Property |  |
| CM_MotorVFD_Base | p_fStaActSpeed | Property |  |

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
