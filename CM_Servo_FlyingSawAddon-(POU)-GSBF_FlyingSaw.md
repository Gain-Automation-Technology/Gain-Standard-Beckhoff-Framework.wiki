
<div style="margin-bottom: 12px;">
	<a href="GSBF_FlyingSaw-library" style="text-decoration:none;">⬅️ Back to GSBF_FlyingSaw Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GSBF_FlyingSaw](GSBF_FlyingSaw-library)

Source: [GSBF_FlyingSaw/POUs/4_Control_Modules/CM_Servo_FlyingSaw/CM_Servo_FlyingSawAddon.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_FlyingSaw/blob/main/GSBF_FlyingSaw/POUs/4_Control_Modules/CM_Servo_FlyingSaw/CM_Servo_FlyingSawAddon.TcPOU)

# CM_Servo_FlyingSawAddon (FUNCTION_BLOCK)

## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Locals](#locals)- [Methods](#methods)
## Class Diagram

```mermaid
classDiagram
    class CM_Servo_FlyingSawAddon {
        +FB_init()
        +m_GearInPos()
        +m_GearInSpeed()
        +m_Main()
        +p_itfAxis
        +s_itfMaster : ITF_CM_Encoder_base
        +s_itfAxis : ITF_CM_Encoder_base
        +s_fbGearInPos : MC_GearInPos
        +s_fbGearInVelo : MC_GearInVelo
    }

    class FB_Base {
    }

    CM_Servo_FlyingSawAddon --|> FB_Base : extends

    class ITF_CM_ServoAddOn {
        <<interface>>
    }

    CM_Servo_FlyingSawAddon ..|> ITF_CM_ServoAddOn : implements
```


## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
|------|------|----------|---------------|-------------|
| FB_init | Method | BOOL | CM_Servo_FlyingSawAddon | Module initialization, set initial data, set interface connection to base CM. |
| m_GearInPos | Method |  | CM_Servo_FlyingSawAddon | Couples the slave (at a set position) to the master (at a set position). Uses the Beckhoff library function MC_GearInPos  Returns TRUE if coupling was succesful |
| m_GearInSpeed | Method |  | CM_Servo_FlyingSawAddon | Couples the slave (at a set speed) to the master (at a set speed). Uses the Beckhoff library function MC_GearInVelo  Returns TRUE if coupling was succesful |
| m_Main | Method |  | CM_Servo_FlyingSawAddon | Main method of the AddOn Control Module |
| p_itfAxis | Property | GSBF.ITF_CM_Encoder_Base | CM_Servo_FlyingSawAddon |  |

## Relationships

### Inheritance/Extension

- Extends: `FB_Base`



## Locals

| Name | Type | Description |
| ---- | ---- | ----------- |
| `s_itfMaster` | `ITF_CM_Encoder_base` |  |
| `s_itfAxis` | `ITF_CM_Encoder_base` |  |
| `s_fbGearInPos` | `MC_GearInPos` |  |
| `s_fbGearInVelo` | `MC_GearInVelo` |  |


## Properties

| Name | Type | DataType | Description |
| ---- | ---- | ---------- | ----------- |
| `p_itfAxis` | `GSBF.ITF_CM_Encoder_Base` | CM_Servo_FlyingSawAddon |  |

## Methods

<details>
<summary><strong>FB_init</strong> → BOOL</summary>

Module initialization, set initial data, set interface connection to base CM.
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `bInitRetains` | `BOOL` | INPUT |  |
| `bInCopyCode` | `BOOL` | INPUT |  |
| `i_itfCM_Encoder` | `ITF_CM_Encoder_base` | INPUT |  |
#### Returns
**BOOL**
</details>
<details>
<summary><strong>m_GearInPos</strong></summary>

Couples the slave (at a set position) to the master (at a set position).
Uses the Beckhoff library function MC_GearInPos 
Returns TRUE if coupling was succesful
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdExecute` | `BOOL` | INPUT |  |
| `i_fAcceleration` | `LREAL` | INPUT |  |
| `i_fDeceleration` | `LREAL` | INPUT |  |
| `i_fJerk` | `LREAL` | INPUT |  |
| `i_fSpeed` | `LREAL` | INPUT |  |
| `i_fMasterSyncPosition` | `LREAL` | INPUT |  |
| `i_fSlaveSyncPosition` | `LREAL` | INPUT |  |
| `i_stSyncMode` | `ST_SyncMode` | INPUT |  |
| `i_fRatioNumerator` | `LREAL` | INPUT |  |
| `i_nRatioDenominator` | `UINT` | INPUT |  |
| `i_itfMaster` | `ITF_CM_Encoder_Base` | INPUT |  |
</details>
<details>
<summary><strong>m_GearInSpeed</strong></summary>

Couples the slave (at a set speed) to the master (at a set speed).
Uses the Beckhoff library function MC_GearInVelo 
Returns TRUE if coupling was succesful
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdExecute` | `BOOL` | INPUT |  |
| `i_fAcceleration` | `LREAL` | INPUT |  |
| `i_fDeceleration` | `LREAL` | INPUT |  |
| `i_fJerk` | `LREAL` | INPUT |  |
| `i_fSpeed` | `LREAL` | INPUT |  |
| `i_stSyncMode` | `ST_SyncMode` | INPUT |  |
| `i_fRatioNumerator` | `LREAL` | INPUT |  |
| `i_nRatioDenominator` | `UINT` | INPUT |  |
| `i_itfMaster` | `ITF_CM_Encoder_Base` | INPUT |  |
</details>
<details>
<summary><strong>m_Main</strong></summary>

Main method of the AddOn Control Module
</details>
