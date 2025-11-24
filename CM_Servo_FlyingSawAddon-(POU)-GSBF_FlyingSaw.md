
<div style="margin-bottom: 12px;">
	<a href="GSBF_FlyingSaw-library" style="text-decoration:none;">⬅️ Back to GSBF_FlyingSaw Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GSBF_FlyingSaw](GSBF_FlyingSaw-library)

Source: [GSBF_FlyingSaw/POUs/4_Control_Modules/CM_Servo_FlyingSaw/CM_Servo_FlyingSawAddon.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_FlyingSaw/blob/main/GSBF_FlyingSaw/POUs/4_Control_Modules/CM_Servo_FlyingSaw/CM_Servo_FlyingSawAddon.TcPOU)


# CM_Servo_FlyingSawAddon (FUNCTION_BLOCK)

## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [Outputs](#outputs)
- [InOuts](#inouts)
- [Properties](#properties)
- [Methods](#methods)

This CM is an AddOn. This CM must be used together with a CM_ServoX.
This CM adds the functionality to a CM_ServoX to use flying saw functions.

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










## Properties
| Name | Type | DataType | Description |
| ---- | ---- | ---------- | ----------- |
| `p_itfAxis` | `ITF_CM_Encoder_Base` | CM_Servo_FlyingSawAddon |  |

## Methods
<details>
<summary><strong>FB_init</strong> → BOOL</summary>

Module initialization, set initial data, set interface connection to base CM.
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `bInitRetains` | `BOOL` | INPUT | if TRUE, the retain variables are initialized (warm start / cold start) |
| `bInCopyCode` | `BOOL` | INPUT | if TRUE, the instance afterwards gets moved into the copy code (online change) |
| `i_itfCM_Encoder` | `ITF_CM_Encoder_base` | INPUT | Interface to Axis |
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
| `i_bCmdExecute` | `BOOL` | INPUT | Re-start sequencer, one cycle high |
| `i_fAcceleration` | `LREAL` | INPUT | New acceleration |
| `i_fDeceleration` | `LREAL` | INPUT | New deceleration |
| `i_fJerk` | `LREAL` | INPUT | New Jerk |
| `i_fSpeed` | `LREAL` | INPUT | New Speed |
| `i_fMasterSyncPosition` | `LREAL` | INPUT | Master synchronisation position |
| `i_fSlaveSyncPosition` | `LREAL` | INPUT | Slave synchronisation position |
| `i_stSyncMode` | `ST_SyncMode` | INPUT | Synchronisation mode |
| `i_fRatioNumerator` | `LREAL` | INPUT | Scale Numerator, Scale = Numerator/Denomerator |
| `i_nRatioDenominator` | `UINT` | INPUT | Scale Denomerator, Scale = Numerator/Denomerator |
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
| `i_bCmdExecute` | `BOOL` | INPUT | Re-start sequencer, one cycle high |
| `i_fAcceleration` | `LREAL` | INPUT | New acceleration |
| `i_fDeceleration` | `LREAL` | INPUT | New deceleration |
| `i_fJerk` | `LREAL` | INPUT | New Jerk |
| `i_fSpeed` | `LREAL` | INPUT | New Speed |
| `i_stSyncMode` | `ST_SyncMode` | INPUT | Synchronisation mode |
| `i_fRatioNumerator` | `LREAL` | INPUT | Scale Numerator, Scale = Numerator/Denomerator |
| `i_nRatioDenominator` | `UINT` | INPUT | Scale Denomerator, Scale = Numerator/Denomerator |
| `i_itfMaster` | `ITF_CM_Encoder_Base` | INPUT |  |
</details>
<details>
<summary><strong>m_Main</strong></summary>

Main method of the AddOn Control Module
</details>
