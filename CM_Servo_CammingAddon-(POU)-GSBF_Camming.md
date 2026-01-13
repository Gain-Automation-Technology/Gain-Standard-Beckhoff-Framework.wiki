
<div style="margin-bottom: 12px;">
	<a href="GSBF_Camming-library" style="text-decoration:none;">⬅️ Back to GSBF_Camming Library</a>
</div>

[Home](Home) · [POUs](POUs) · [GSBF_Camming](GSBF_Camming-library)

Source: [GSBF_Camming/POUs/4_Control_Modules/CM_Servo_Camming/CM_Servo_CammingAddon.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Camming/blob/main/GSBF_Camming/POUs/4_Control_Modules/CM_Servo_Camming/CM_Servo_CammingAddon.TcPOU)


# CM_Servo_CammingAddon (FUNCTION_BLOCK)




## Contents

- [Class Diagram](#class-diagram)
- [Outputs](#outputs)
- [Properties](#properties)
- [Methods](#methods)

This CM is an AddOn. This CM must be used together with a CM_ServoX.<br>This CM adds the functionality to a CM_ServoX to use camming functions.

## Class Diagram
```mermaid
classDiagram
    class CM_Servo_CammingAddon {
        +q_bCamInSync : BOOL
        +p_itfAxis : ITF_CM_Encoder_Base
        +FB_init() : BOOL
        +m_CamIn()
        +m_CamScale()
        +m_Main()
    }

    class FB_Base {
    }

    CM_Servo_CammingAddon --|> FB_Base : extends

    class ITF_CM_ServoAddOn {
        <<interface>>
    }

    CM_Servo_CammingAddon ..|> ITF_CM_ServoAddOn : implements
```





## Outputs
| Name | Type | Inherited From | Description |
| ---- | ---- | -------------- | ----------- |
| `q_bCamInSync` | `BOOL` |  | CAM IN in sync > axis is coupled and cam is queued |







## Properties
| Name | Type | Inherited From | Description |
| ---- | ---- | ---------- | ----------- |
| `p_itfAxis` | `ITF_CM_Encoder_Base` |  |  |

## Methods
<details>
<summary><strong>FB_init</strong> → BOOL</summary>

Module initialization, set initial data, set interface connection to base CM.
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `bInitRetains` | `BOOL` | INPUT | if TRUE, the retain variables are initialized (warm start / cold start) |
| `bInCopyCode` | `BOOL` | INPUT | if TRUE, the instance afterwards gets moved into the copy code (online change) |
| `i_itfCM_Encoder` | `ITF_CM_Encoder_Base` | INPUT | Interface to Axis |
#### Returns
**BOOL**
</details>
<details>
<summary><strong>m_CamIn</strong></summary>

Activates a master-slave coupling (by a cam-table coupling).<br>Uses the Beckhoff library function MC_CamIn_V2 <br>Returns TRUE if cam-coupling was succesful
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdExecute` | `BOOL` | INPUT | Re-start sequencer, one cycle high |
| `i_fMasterOffset` | `LREAL` | INPUT | Offset master axis |
| `i_fSlaveOffset` | `LREAL` | INPUT | Offset slave axis |
| `i_fMasterScale` | `LREAL` | INPUT | Scale master axis |
| `i_fSlaveScale` | `LREAL` | INPUT | Scale slave axis |
| `i_bMasterOffsetIsRelative` | `BOOL` | INPUT | Master offset is relative |
| `i_bSlaveOffsetIsRelative` | `BOOL` | INPUT | slave offset is relative |
| `i_nCamTableId` | `UINT` | INPUT | Cam table ID |
| `i_fMasterActivationPos` | `LREAL` | INPUT | Scaling pos on Master Cam |
| `i_mcCamOperationMode` | `MC_CamOperationMode` | INPUT | Cam operation mode |
| `i_InterpolationType` | `MC_InterpolationType` | INPUT | Cam Interpolation type |
| `i_nReferenceCamTableID` | `UINT` | INPUT | Referenced cam id |
| `i_mcCamActivationMode` | `MC_CamActivationMode` | INPUT | Cam Activation mode > default instantaneous |
| `i_mcMasterScalingMode` | `MC_CamScalingMode` | INPUT | Master scaling mode > default scaling off |
| `i_mcSlaveScalingMode` | `MC_CamScalingMode` | INPUT | Slave scaling mode > default auto offset |
| `i_itfMaster` | `ITF_CM_Encoder_Base` | INPUT |  |
</details>
<details>
<summary><strong>m_CamScale</strong></summary>

Set new scale and/or offset for an active coupling by cam-table.<br>Uses the Beckhoff library function MC_CamScaling_V2 <br>Returns TRUE if scale adjustment was succesful
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdExecute` | `BOOL` | INPUT | Re-start sequencer, one cycle high |
| `i_fSlaveOffset` | `LREAL` | INPUT | Offset slave axis |
| `i_fMasterOffset` | `LREAL` | INPUT | Offset master axis |
| `i_fSlaveScale` | `LREAL` | INPUT | Scale slave axis |
| `i_fMasterScale` | `LREAL` | INPUT | Scale master axis |
| `i_bMasterOffsetIsRelative` | `BOOL` | INPUT |  |
| `i_bSlaveOffsetIsRelative` | `BOOL` | INPUT |  |
| `i_nCamTableId` | `UINT` | INPUT | Cam table ID |
| `i_fMasterActivationPos` | `LREAL` | INPUT | Scaling pos on Master Cam |
| `i_mcCamActivationMode` | `MC_CamActivationMode` | INPUT | Cam Activation mode > default instantaneous |
| `i_mcMasterScalingMode` | `MC_CamScalingMode` | INPUT | Master scaling mode > default scaling off |
| `i_mcSlaveScalingMode` | `MC_CamScalingMode` | INPUT | Slave scaling mode > default auto offset |
</details>
<details>
<summary><strong>m_Main</strong></summary>

Main method of the AddOn Control Module
</details>
