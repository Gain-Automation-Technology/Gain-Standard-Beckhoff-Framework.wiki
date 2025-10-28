

<div style="display: flex; gap: 12px; margin-bottom: 18px; flex-wrap: wrap;">
	<a href="GBL_FlyingSaw-library" style="background: #667eea; color: white; padding: 8px 18px; border-radius: 6px; text-decoration: none; font-weight: bold;">⬅️ Back to GBL_FlyingSaw Library</a>
	<a href="POUs-GBL_FlyingSaw.md" style="background: #764ba2; color: white; padding: 8px 18px; border-radius: 6px; text-decoration: none; font-weight: bold;">POUs (GBL_FlyingSaw)</a>
</div>

# CM_Servo_FlyingSawAddon (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL_FlyingSaw](GBL_FlyingSaw-library)

Source: [GBL_FlyingSaw/POUs/4_Control_Modules/CM_Servo_FlyingSaw/CM_Servo_FlyingSawAddon.TcPOU](GBL_FlyingSaw/POUs/4_Control_Modules/CM_Servo_FlyingSaw/CM_Servo_FlyingSawAddon.TcPOU)
## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Methods](#methods)
## Class Diagram

```mermaid
classDiagram
    class CM_Servo_FlyingSawAddon {
        +FB_init()
        +m_GearInPos()
        +m_GearInSpeed()
        +m_Main()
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


## Total Members Overview

| Inherited from | Name | Type | Description |
|---------------|------|------|-------------|
| CM_Servo_FlyingSawAddon | FB_init | Method | Module initialization, set initial data, set interface connection to base CM. |
| CM_Servo_FlyingSawAddon | m_GearInPos | Method | Couples the slave (at a set position) to the master (at a set position). Uses the Beckhoff library function MC_GearInPos  Returns TRUE if coupling was succesful |
| CM_Servo_FlyingSawAddon | m_GearInSpeed | Method | Couples the slave (at a set speed) to the master (at a set speed). Uses the Beckhoff library function MC_GearInVelo  Returns TRUE if coupling was succesful |
| CM_Servo_FlyingSawAddon | m_Main | Method | Main method of the AddOn Control Module |
| CM_Servo_FlyingSawAddon | p_itfAxis | Property |  |

## Relationships

### Inheritance/Extension

- Extends: `FB_Base`




## Methods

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
