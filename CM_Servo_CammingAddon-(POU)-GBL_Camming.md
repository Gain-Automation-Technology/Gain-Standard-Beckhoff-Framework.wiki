# CM_Servo_CammingAddon (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL_Camming](GBL_Camming-library)

Source: [GBL_Camming/POUs/4_Control_Modules/CM_Servo_Camming/CM_Servo_CammingAddon.TcPOU](https://github.com/Gain-Automation-Technology/GBL_Camming/blob/main/GBL_Camming/POUs/4_Control_Modules/CM_Servo_Camming/CM_Servo_CammingAddon.TcPOU)

## Contents

- [Class Diagram](#class-diagram)
- [Outputs](#outputs)
- [Locals](#locals)
- [Methods](#methods)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class CM_Servo_CammingAddon {
        +q_bCamInSync: BOOL
        +FB_init() BOOL
        +m_CamIn()
        +m_CamScale()
        +m_Main()
        +m_AddHmi(): BOOL
        +p_itfAxis
    }

    class FB_Base {
    }

    CM_Servo_CammingAddon --|> FB_Base : extends

    class ITF_CM_ServoAddOn {
        <<interface>>
    }

    CM_Servo_CammingAddon ..|> ITF_CM_ServoAddOn : implements
```

## Relationships

### Inheritance/Extension

- Extends: `FB_Base`
### Interfaces/Implements

- Implements: `ITF_CM_ServoAddOn`

## Related Components

This POU uses the following components:- `ITF_CM_Encoder`- `MC_CamIn_V2`- `MC_CamScaling_V2`- `ST_CamInOptions_V2`- `ST_CamScalingData`- `ST_CamScalingOptions_V2`

## Outputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `q_bCamInSync` |`BOOL`| `` | CAM IN in sync &gt; axis is coupled and cam is queued |

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_itfMaster` |`ITF_CM_Encoder`| `` |  |
| `s_itfAxis` |`ITF_CM_Encoder`| `` |  |
| `s_fbCamIn` |`MC_CamIn_V2`| `` |  |
| `s_stCamInScaling` |`ST_CamScalingData`| `` |  |
| `s_stCamInOptions` |`ST_CamInOptions_V2`| `` |  |
| `s_fbCamScale` |`MC_CamScaling_V2`| `` |  |
| `s_stCamScaleScaling` |`ST_CamScalingData`| `` |  |
| `s_stCamScaleOptions` |`ST_CamScalingOptions_V2`| `` |  |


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
<summary><strong>m_CamIn</strong></summary>

Activates a master-slave coupling (by a cam-table coupling).
Uses the Beckhoff library function MC_CamIn_V2 
Returns TRUE if cam-coupling was succesful

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdReset` | `BOOL` | INPUT |  |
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
| `i_itfMaster` | `ITF_CM_Encoder` | INPUT |  |

</details>

<details>
<summary><strong>m_CamScale</strong></summary>

Set new scale and/or offset for an active coupling by cam-table.
Uses the Beckhoff library function MC_CamScaling_V2 
Returns TRUE if scale adjustment was succesful

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdReset` | `BOOL` | INPUT |  |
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

## Properties

<details>
<summary><strong>p_itfAxis</strong></summary>

```st
PROPERTY p_itfAxis : GBL.ITF_CM_Encoder
```

</details>

