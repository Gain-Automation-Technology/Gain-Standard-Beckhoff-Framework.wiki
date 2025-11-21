
<div style="margin-bottom: 12px;">
	<a href="GSBF_Camming-library" style="text-decoration:none;">⬅️ Back to GSBF_Camming Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GSBF_Camming](GSBF_Camming-library)

Source: [GSBF_Camming/POUs/4_Control_Modules/CM_Servo_Camming/CM_Servo_CammingAddon.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Camming/blob/main/GSBF_Camming/POUs/4_Control_Modules/CM_Servo_Camming/CM_Servo_CammingAddon.TcPOU)


# CM_Servo_CammingAddon (FUNCTION_BLOCK)

## Contents

- [Class Diagram](#class-diagram)
- [Properties](#properties)
- [Methods](#methods)

This CM is an AddOn. This CM must be used together with a CM_ServoX.
This CM adds the functionality to a CM_ServoX to use camming functions.

## Class Diagram
```mermaid
classDiagram
    class CM_Servo_CammingAddon {
        +FB_init()
        +m_CamIn()
        +m_CamScale()
        +m_Main()
        +p_itfAxis
        +q_bCamInSync : BOOL
    }

    class FB_Base {
    }

    CM_Servo_CammingAddon --|> FB_Base : extends

    class ITF_CM_ServoAddOn {
        <<interface>>
    }

    CM_Servo_CammingAddon ..|> ITF_CM_ServoAddOn : implements
```

## Properties
| Name | Type | DataType | Description |
| ---- | ---- | ---------- | ----------- |
| `p_itfAxis` | `ITF_CM_Encoder_Base` | CM_Servo_CammingAddon |  |

## Methods
<details>
<summary><strong>FB_init</strong> → BOOL</summary>

Module initialization, set initial data, set interface connection to base CM.
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `bInitRetains` | `BOOL` | INPUT |  |
| `bInCopyCode` | `BOOL` | INPUT |  |
| `i_itfCM_Encoder` | `ITF_CM_Encoder_Base` | INPUT |  |
#### Returns
**BOOL**
</details>
<details>
<summary><strong>m_CamIn</strong></summary>

Activates a master-slave coupling (by a cam-table coupling).
Uses the Beckhoff library function MC_CamIn_V2 
Returns TRUE if cam-coupling was succesful
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdExecute` | `BOOL` | INPUT |  |
| `i_fMasterOffset` | `LREAL` | INPUT |  |
| `i_fSlaveOffset` | `LREAL` | INPUT |  |
| `i_fMasterScale` | `LREAL` | INPUT |  |
| `i_fSlaveScale` | `LREAL` | INPUT |  |
| `i_bMasterOffsetIsRelative` | `BOOL` | INPUT |  |
| `i_bSlaveOffsetIsRelative` | `BOOL` | INPUT |  |
| `i_nCamTableId` | `UINT` | INPUT |  |
| `i_fMasterActivationPos` | `LREAL` | INPUT |  |
| `i_mcCamOperationMode` | `MC_CamOperationMode` | INPUT |  |
| `i_InterpolationType` | `MC_InterpolationType` | INPUT |  |
| `i_nReferenceCamTableID` | `UINT` | INPUT |  |
| `i_mcCamActivationMode` | `MC_CamActivationMode` | INPUT |  |
| `i_mcMasterScalingMode` | `MC_CamScalingMode` | INPUT |  |
| `i_mcSlaveScalingMode` | `MC_CamScalingMode` | INPUT |  |
| `i_itfMaster` | `ITF_CM_Encoder_Base` | INPUT |  |
</details>
<details>
<summary><strong>m_CamScale</strong></summary>

Set new scale and/or offset for an active coupling by cam-table.
Uses the Beckhoff library function MC_CamScaling_V2 
Returns TRUE if scale adjustment was succesful
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdExecute` | `BOOL` | INPUT |  |
| `i_fSlaveOffset` | `LREAL` | INPUT |  |
| `i_fMasterOffset` | `LREAL` | INPUT |  |
| `i_fSlaveScale` | `LREAL` | INPUT |  |
| `i_fMasterScale` | `LREAL` | INPUT |  |
| `i_bMasterOffsetIsRelative` | `BOOL` | INPUT |  |
| `i_bSlaveOffsetIsRelative` | `BOOL` | INPUT |  |
| `i_nCamTableId` | `UINT` | INPUT |  |
| `i_fMasterActivationPos` | `LREAL` | INPUT |  |
| `i_mcCamActivationMode` | `MC_CamActivationMode` | INPUT |  |
| `i_mcMasterScalingMode` | `MC_CamScalingMode` | INPUT |  |
| `i_mcSlaveScalingMode` | `MC_CamScalingMode` | INPUT |  |
</details>
<details>
<summary><strong>m_Main</strong></summary>

Main method of the AddOn Control Module
</details>
