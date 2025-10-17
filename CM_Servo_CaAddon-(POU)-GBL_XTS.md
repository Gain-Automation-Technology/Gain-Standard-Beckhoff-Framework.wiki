
<div style="margin-bottom: 12px;">
	<a href="../" style="text-decoration:none;">⬅️ Back to GBL_XTS Library</a>
</div>

# CM_Servo_CaAddon (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL_XTS](GBL_XTS-library)

Source: [GBL_XTS/POUs/4_Control_Modules/CM_Servo_CA/CM_Servo_CaAddon.TcPOU](https://github.com/Gain-Automation-Technology/GBL_XTS/blob/main/GBL_XTS/POUs/4_Control_Modules/CM_Servo_CA/CM_Servo_CaAddon.TcPOU)


## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Methods](#methods)

## Class Diagram

```mermaid
classDiagram
    class CM_Servo_CaAddon {
        +m_AddAxisToGroup()
        +m_GearInPosCA()
        +m_HaltCA()
        +m_Main()
        +m_MoveAbsoluteCA()
        +m_UpdateAxisState()
        +p_bStaInPosCA
        +p_bStaInPosToleranceCA
        +p_fStaReqGap
        +p_itfAxis
    }

    class FB_Base {
    }

    CM_Servo_CaAddon --|> FB_Base : extends

    class ITF_CM_ServoAddOn {
        <<interface>>
    }

    CM_Servo_CaAddon ..|> ITF_CM_ServoAddOn : implements

    class ITF_CM_Servo_CA_Addon {
        <<interface>>
    }

    CM_Servo_CaAddon ..|> ITF_CM_Servo_CA_Addon : implements
```


## Total Members Overview

| Inherited from | Name | Type | Description |
|---------------|------|------|-------------|
| CM_Servo_CaAddon | m_AddAxisToGroup | Method | Add axis to group |
| CM_Servo_CaAddon | m_GearInPosCA | Method | Couples the slave (at a set position) to the master (at a set position). Uses the Beckhoff library function MC_GearInPos  Returns TRUE if coupling was succesful |
| CM_Servo_CaAddon | m_HaltCA | Method | Stops an axis with a defined braking ramp.  Uses the Beckhoff library function MC_HaltCA Returns TRUE if axis is stopped. |
| CM_Servo_CaAddon | m_Main | Method | Main method of the AddOn Control Module |
| CM_Servo_CaAddon | m_MoveAbsoluteCA | Method | Start absolute movement. Give acceleration, deceleration, jerk, speed and position as input. Uses the Beckhoff library function MC_MoveAbsoluteCA   Can only be used when axis is added to AXES_GROUP_REF.  Returns TRUE when movement is started |
| CM_Servo_CaAddon | m_UpdateAxisState | Method | Set axis state |
| CM_Servo_CaAddon | p_bStaInPosCA | Property |  |
| CM_Servo_CaAddon | p_bStaInPosToleranceCA | Property |  |
| CM_Servo_CaAddon | p_fStaReqGap | Property |  |
| CM_Servo_CaAddon | p_itfAxis | Property |  |

## Relationships

### Inheritance/Extension

- Extends: `FB_Base`
### Interfaces/Implements

- Implements: `ITF_CM_ServoAddOn`, `ITF_CM_Servo_CA_Addon`


## Methods

<details>
<summary><strong>m_AddAxisToGroup</strong> → BOOL</summary>

Add axis to group

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdExecute` | `BOOL` | INPUT |  |
| `i_tIdentInGroup` | `IDENT_IN_GROUP_REF` | INPUT |  |
| `i_rAxesGroupRef` | `REFERENCE TO AXES_GROUP_REF` | INPUT |  |

#### Returns
**BOOL**

</details>

<details>
<summary><strong>m_GearInPosCA</strong></summary>

Couples the slave (at a set position) to the master (at a set position).
Uses the Beckhoff library function MC_GearInPos 
Returns TRUE if coupling was succesful

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdReset` | `BOOL` | INPUT |  |
| `i_fAcceleration` | `LREAL` | INPUT |  |
| `i_fDeceleration` | `LREAL` | INPUT |  |
| `i_fJerk` | `LREAL` | INPUT |  |
| `i_fSpeed` | `LREAL` | INPUT |  |
| `i_fGap` | `LREAL` | INPUT |  |
| `i_fMasterSyncPosition` | `LREAL` | INPUT |  |
| `i_fSlaveSyncPosition` | `LREAL` | INPUT |  |
| `i_stSyncStrategy` | `MC_SYNC_STRATEGY` | INPUT |  |
| `i_fSlaveScale` | `LREAL` | INPUT |  |
| `i_fMasterScale` | `LREAL` | INPUT |  |
| `i_itfMaster` | `ITF_CM_Encoder` | INPUT |  |

</details>

<details>
<summary><strong>m_HaltCA</strong></summary>

Stops an axis with a defined braking ramp. 
Uses the Beckhoff library function MC_HaltCA
Returns TRUE if axis is stopped.

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdExecute` | `BOOL` | INPUT |  |
| `i_fDeceleration` | `LREAL` | INPUT |  |
| `i_fJerk` | `LREAL` | INPUT |  |
| `i_fGap` | `LREAL` | INPUT |  |

</details>

<details>
<summary><strong>m_Main</strong></summary>

Main method of the AddOn Control Module

</details>

<details>
<summary><strong>m_MoveAbsoluteCA</strong></summary>

Start absolute movement. Give acceleration, deceleration, jerk, speed and position as input.
Uses the Beckhoff library function MC_MoveAbsoluteCA  
Can only be used when axis is added to AXES_GROUP_REF. 
Returns TRUE when movement is started

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdExecute` | `BOOL` | INPUT |  |
| `i_fAcceleration` | `LREAL` | INPUT |  |
| `i_fDeceleration` | `LREAL` | INPUT |  |
| `i_fJerk` | `LREAL` | INPUT |  |
| `i_fSpeed` | `LREAL` | INPUT |  |
| `i_fPosition` | `LREAL` | INPUT |  |
| `i_fGap` | `LREAL` | INPUT |  |
| `i_eBufferMode` | `MC_BUFFER_MODE` | INPUT |  |
| `i_sLogHint` | `STRING` | INPUT |  |

</details>

<details>
<summary><strong>m_UpdateAxisState</strong></summary>

Set axis state

</details>

