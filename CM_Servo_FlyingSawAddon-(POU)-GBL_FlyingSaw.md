# CM_Servo_FlyingSawAddon (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL_FlyingSaw](GBL_FlyingSaw-library)

Source: [GBL_FlyingSaw/POUs/4_Control_Modules/CM_Servo_FlyingSaw/CM_Servo_FlyingSawAddon.TcPOU](https://github.com/Gain-Automation-Technology/GBL_FlyingSaw/blob/main/GBL_FlyingSaw/POUs/4_Control_Modules/CM_Servo_FlyingSaw/CM_Servo_FlyingSawAddon.TcPOU)

## Contents

- [Class Diagram](#class-diagram)
- [Locals](#locals)
- [Methods](#methods)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class CM_Servo_FlyingSawAddon {
        +FB_init() BOOL
        +m_GearInPos()
        +m_GearInSpeed()
        +m_Main()
        +m_AddHmi(): BOOL
        +p_itfAxis
    }

    class FB_Base {
    }

    CM_Servo_FlyingSawAddon --|> FB_Base : extends

    class ITF_CM_ServoAddOn {
        <<interface>>
    }

    CM_Servo_FlyingSawAddon ..|> ITF_CM_ServoAddOn : implements
```

## Relationships

### Inheritance/Extension

- Extends: `FB_Base`
### Interfaces/Implements

- Implements: `ITF_CM_ServoAddOn`

## 🔗 Related Components

This component uses the following components:

- `ITF_CM_Encoder`
- `MC_GearInPos`
- `MC_GearInVelo`

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_itfMaster` |`ITF_CM_Encoder`| `` |  |
| `s_itfAxis` |`ITF_CM_Encoder`| `` |  |
| `s_fbGearInPos` |`MC_GearInPos`| `` |  |
| `s_fbGearInVelo` |`MC_GearInVelo`| `` |  |


## Methods

<details>
<summary><strong>_m_CallMCFunctions</strong></summary>

Call mc functions

</details>

<details>
<summary><strong>FB_init</strong> → BOOL</summary>

Module initialization, set initial data, set interface connection to base CM.

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `bInitRetains` | `BOOL` | INPUT |  |
| `bInCopyCode` | `BOOL` | INPUT |  |
| `i_itfCM_Encoder` | `ITF_CM_Encoder` | INPUT |  |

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
| `i_bCmdReset` | `BOOL` | INPUT |  |
| `i_fAcceleration` | `LREAL` | INPUT |  |
| `i_fDeceleration` | `LREAL` | INPUT |  |
| `i_fJerk` | `LREAL` | INPUT |  |
| `i_fSpeed` | `LREAL` | INPUT |  |
| `i_fMasterSyncPosition` | `LREAL` | INPUT |  |
| `i_fSlaveSyncPosition` | `LREAL` | INPUT |  |
| `i_stSyncMode` | `ST_SyncMode` | INPUT |  |
| `i_fRatioNumerator` | `LREAL` | INPUT |  |
| `i_nRatioDenominator` | `UINT` | INPUT |  |
| `i_itfMaster` | `ITF_CM_Encoder` | INPUT |  |

</details>

<details>
<summary><strong>m_GearInSpeed</strong></summary>

Couples the slave (at a set speed) to the master (at a set speed).
Uses the Beckhoff library function MC_GearInVelo 
Returns TRUE if coupling was succesful

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdReset` | `BOOL` | INPUT |  |
| `i_fAcceleration` | `LREAL` | INPUT |  |
| `i_fDeceleration` | `LREAL` | INPUT |  |
| `i_fJerk` | `LREAL` | INPUT |  |
| `i_fSpeed` | `LREAL` | INPUT |  |
| `i_stSyncMode` | `ST_SyncMode` | INPUT |  |
| `i_fRatioNumerator` | `LREAL` | INPUT |  |
| `i_nRatioDenominator` | `UINT` | INPUT |  |
| `i_itfMaster` | `ITF_CM_Encoder` | INPUT |  |

</details>

<details>
<summary><strong>m_Main</strong></summary>

Main method of the AddOn Control Module

</details>

## Properties

<details>
<summary><strong>p_itfAxis</strong></summary>

```st
PROPERTY p_itfAxis : GBL.ITF_CM_Encoder
```

</details>

