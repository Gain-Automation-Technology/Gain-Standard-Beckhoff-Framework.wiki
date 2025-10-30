
<div style="margin-bottom: 12px;">
	<a href="GBL-library" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

# CM_MotorVFD_Lenze_i5xx (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Motor/CM_MotorVFD/CM_MotorVFD_Lenze_i5xx/CM_MotorVFD_Lenze_i5xx.TcPOU](GBL/POUs/4_Control_Modules/Motor/CM_MotorVFD/CM_MotorVFD_Lenze_i5xx/CM_MotorVFD_Lenze_i5xx.TcPOU)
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
| m_ReadParameters | Method |  | CM_MotorVFD_Lenze_i5xx | Method to retrieve all configured servicedata parameters from inverter.  Items will be saved in rDrivePar. Returns TRUE if parameters are read. |
| m_StartFwd | Method |  | CM_MotorVFD_Lenze_i5xx | Method to move the motor. Call once to start, use M_Halt to stop. Returns TRUE if motor is running at wanted speed AND in the wanted direction (Forward). |
| m_StartRev | Method |  | CM_MotorVFD_Lenze_i5xx | Method to, if allowed, reverse the motor. Call once to start, use M_Halt to stop. Returns TRUE if motor is running AT wanted speed AND in the wanted direction (Reverse). |
| m_WriteParameters | Method |  | CM_MotorVFD_Lenze_i5xx | Method to Load all configured servicedata parameters to the inverter and give the command to store them.  Items will be retrieved FROM stServiceData.astParameter[x].rLocalPar. Returns TRUE if parameters are written or has failed to write all parameters. |
| p_bStaReady | Property |  | CM_MotorVFD_Lenze_i5xx |  |
| p_itfConfig | Property |  | CM_MotorVFD_Lenze_i5xx |  |
| p_itfStatistics | Property |  | CM_MotorVFD_Lenze_i5xx |  |
| m_Main | Method |  | CM_MotorVFD_Base | Main method of the FB |
| m_Stop | Method |  | CM_MotorVFD_Base | Method to stop the motor, enables brake and returns true when velocity is zero. Returns TRUE if motorspeed is equal to zero. |
| p_bStaMovingFwd | Property |  | CM_MotorVFD_Base |  |
| p_bStaMovingRev | Property |  | CM_MotorVFD_Base |  |
| p_bStaRunAtVelocity | Property |  | CM_MotorVFD_Base |  |
| p_bStaStandstill | Property |  | CM_MotorVFD_Base |  |
| p_fStaActSpeed | Property |  | CM_MotorVFD_Base |  |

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
<summary><strong>m_Main <em>(inherited from CM_MotorVFD_Base)</em></strong></summary>

Main method of the FB
</details>
<details>
<summary><strong>m_Stop <em>(inherited from CM_MotorVFD_Base)</em></strong></summary>

Method to stop the motor, enables brake and returns true when velocity is zero.
Returns TRUE if motorspeed is equal to zero.
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCfgQuickStop` | `BOOL` | INPUT |  |
</details>
