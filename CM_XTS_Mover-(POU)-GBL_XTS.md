
<div style="margin-bottom: 12px;">
	<a href="../" style="text-decoration:none;">⬅️ Back to GBL_XTS Library</a>
</div>

# CM_XTS_Mover (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL_XTS](GBL_XTS-library)

Source: [GBL_XTS/POUs/4_Control_Modules/CM_XTS_Mover/CM_XTS_Mover.TcPOU](https://github.com/Gain-Automation-Technology/GBL_XTS/blob/main/GBL_XTS/POUs/4_Control_Modules/CM_XTS_Mover/CM_XTS_Mover.TcPOU)


## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Inputs](#inputs)
- [Methods](#methods)

## Class Diagram

```mermaid
classDiagram
    class CM_XTS_Mover {
        +m_ClearStationFromMover()
        +m_SetArrivedAtStation()
        +m_SetBusyAtStation()
        +m_SetDoneAtStation()
        +m_SetNewDestination()
        +m_AddAxisToGroup() : CM_Servo_CaAddon
        +m_GearInPosCA() : CM_Servo_CaAddon
        +m_HaltCA() : CM_Servo_CaAddon
        +m_Main() : CM_Servo_CaAddon
        +m_MoveAbsoluteCA() : CM_Servo_CaAddon
        +m_UpdateAxisState() : CM_Servo_CaAddon
        +p_bStaAtStation
        +p_bStaHasJob
        +p_bStaTrackReady
        +p_eStatus
        +p_itfMoverStation
        +p_itfServo
        +p_itfServo_CA_Addon
        +p_nActiveStation
        +p_nMoverNr
        +p_nNextDestination
        +p_bStaInPosCA : CM_Servo_CaAddon
        +p_bStaInPosToleranceCA : CM_Servo_CaAddon
        +p_fStaReqGap : CM_Servo_CaAddon
        +p_itfAxis : CM_Servo_CaAddon
    }

    class CM_Servo_CaAddon {
    }

    CM_XTS_Mover --|> CM_Servo_CaAddon : extends

    class ITF_CM_XTS_Mover {
        <<interface>>
    }

    CM_XTS_Mover ..|> ITF_CM_XTS_Mover : implements

    class ITF_CM_XTS_MoverStation {
        <<interface>>
    }

    CM_XTS_Mover ..|> ITF_CM_XTS_MoverStation : implements
```


## Total Members Overview

| Inherited from | Name | Type | Description |
|---------------|------|------|-------------|
| CM_XTS_Mover | m_ClearStationFromMover | Method | Reset station from mover |
| CM_XTS_Mover | m_SetArrivedAtStation | Method | Set arrived at station |
| CM_XTS_Mover | m_SetBusyAtStation | Method | Set busy at station |
| CM_XTS_Mover | m_SetDoneAtStation | Method | Set done at station |
| CM_XTS_Mover | m_SetNewDestination | Method | Set new destination |
| CM_XTS_Mover | p_bStaAtStation | Property |  |
| CM_XTS_Mover | p_bStaHasJob | Property |  |
| CM_XTS_Mover | p_bStaTrackReady | Property |  |
| CM_XTS_Mover | p_eStatus | Property |  |
| CM_XTS_Mover | p_itfMoverStation | Property |  |
| CM_XTS_Mover | p_itfServo | Property |  |
| CM_XTS_Mover | p_itfServo_CA_Addon | Property |  |
| CM_XTS_Mover | p_nActiveStation | Property |  |
| CM_XTS_Mover | p_nMoverNr | Property |  |
| CM_XTS_Mover | p_nNextDestination | Property |  |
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

- Extends: [CM_Servo_CaAddon](CM_Servo_CaAddon-%28POU%29-GBL_XTS)
### Interfaces/Implements

- Implements: `ITF_CM_XTS_Mover`, `ITF_CM_XTS_MoverStation`

## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_nMoverNr` |`INT`| `` |  |
| `i_itfTransportManager` |`ITF_XTS_Manager`| `` |  |


## Methods

<details>
<summary><strong>m_ClearStationFromMover</strong> → BOOL</summary>

Reset station from mover

#### Returns
**BOOL**

</details>

<details>
<summary><strong>m_SetArrivedAtStation</strong> → BOOL</summary>

Set arrived at station

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_nStationNumber` | `INT` | INPUT |  |

#### Returns
**BOOL**

</details>

<details>
<summary><strong>m_SetBusyAtStation</strong> → BOOL</summary>

Set busy at station

#### Returns
**BOOL**

</details>

<details>
<summary><strong>m_SetDoneAtStation</strong> → BOOL</summary>

Set done at station

#### Returns
**BOOL**

</details>

<details>
<summary><strong>m_SetNewDestination</strong> → BOOL</summary>

Set new destination

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_nNextDestination` | `INT` | INPUT |  |

#### Returns
**BOOL**

</details>

<details>
<summary><strong>m_AddAxisToGroup <em>(inherited from CM_Servo_CaAddon)</em></strong> → BOOL</summary>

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
<summary><strong>m_GearInPosCA <em>(inherited from CM_Servo_CaAddon)</em></strong></summary>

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
<summary><strong>m_HaltCA <em>(inherited from CM_Servo_CaAddon)</em></strong></summary>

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
<summary><strong>m_Main <em>(inherited from CM_Servo_CaAddon)</em></strong></summary>

Main method of the AddOn Control Module

</details>

<details>
<summary><strong>m_MoveAbsoluteCA <em>(inherited from CM_Servo_CaAddon)</em></strong></summary>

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
<summary><strong>m_UpdateAxisState <em>(inherited from CM_Servo_CaAddon)</em></strong></summary>

Set axis state

</details>

