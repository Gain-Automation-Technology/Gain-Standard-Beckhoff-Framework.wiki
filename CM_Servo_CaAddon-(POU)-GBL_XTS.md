# CM_Servo_CaAddon (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL_XTS](GBL_XTS-library)

Source: [GBL_XTS/POUs/4_Control_Modules/CM_Servo_CA/CM_Servo_CaAddon.TcPOU](https://github.com/Gain-Automation-Technology/GBL_XTS/blob/main/GBL_XTS/POUs/4_Control_Modules/CM_Servo_CA/CM_Servo_CaAddon.TcPOU)

## Contents

- [Class Diagram](#class-diagram)
- [Locals](#locals)
- [Methods](#methods)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class CM_Servo_CaAddon {
        +m_AddAxisToGroup() BOOL
        +m_GearInPosCA()
        +m_HaltCA()
        +m_Main()
        +m_MoveAbsoluteCA()
        +m_UpdateAxisState()
        +m_AddHmi(): BOOL
        +p_bStaInPosCA
        +p_bStaInPosToleranceCA
        +p_fStaReqGap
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

## Relationships

### Inheritance/Extension

- Extends: `FB_Base`
### Interfaces/Implements

- Implements: `ITF_CM_ServoAddOn`, `ITF_CM_Servo_CA_Addon`

## 🔗 Related Components

This component uses the following components:

- `ITF_CM_Encoder`
- `ITF_CM_ServoBase`
- `MC_AddAxisToGroup`
- `MC_GearInPosCA`
- `MC_HaltCA`
- `MC_MoveAbsoluteCA`

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_itfEncoder` |`ITF_CM_Encoder`| `` |  |
| `s_itfServo` |`ITF_CM_ServoBase`| `` |  |
| `s_itfMaster` |`ITF_CM_Encoder`| `` |  |
| `s_rAxesGroupRef` |`REFERENCE TO AXES_GROUP_REF`| `` |  |
| `s_fbHaltCA` |`MC_HaltCA`| `` | Halt with collision avoidance |
| `s_fbMoveAbsoluteCA1` |`MC_MoveAbsoluteCA`| `` | Move absolute collision avoidance |
| `s_fbMoveAbsoluteCA2` |`MC_MoveAbsoluteCA`| `` | Move absolute collision avoidance |
| `s_fbAddAxisToGroup` |`MC_AddAxisToGroup`| `` | Add axis to motion group |
| `s_fbGearInPosCA` |`MC_GearInPosCA`| `` | Gear in position (Flying Saw) |
| `s_bIgnoreAtPos` |`BOOL`| `` |  |
| `s_bNCAtPosCA` |`BOOL`| `` |  |
| `s_bNCAtTargetPos` |`BOOL`| `` |  |
| `s_bStaInPosCA` |`BOOL`| `` |  |
| `s_fStaReqGap` |`LREAL`| `` |  |


## Methods

<details>
<summary><strong>_m_CallMCFunctions</strong></summary>

Call mc functions

</details>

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

## Properties

<details>
<summary><strong>p_bStaInPosCA</strong></summary>

```st
PROPERTY p_bStaInPosCA : = &#39;call&#39;}
```

</details>

<details>
<summary><strong>p_bStaInPosToleranceCA</strong></summary>

```st
PROPERTY p_bStaInPosToleranceCA : = &#39;call&#39;}
```

</details>

<details>
<summary><strong>p_fStaReqGap</strong></summary>

```st
PROPERTY p_fStaReqGap : = &#39;call&#39;}
```

</details>

<details>
<summary><strong>p_itfAxis</strong></summary>

```st
PROPERTY p_itfAxis : ITF_CM_Encoder
```

</details>

