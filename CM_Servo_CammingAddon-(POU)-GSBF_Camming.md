[Home](Home) · [POUs](POUs) · [GSBF_Camming](GSBF_Camming-library)

# CM_Servo_CammingAddon (FUNCTION_BLOCK)

Source: [GSBF_Camming/POUs/4_Control_Modules/CM_Servo_Camming/CM_Servo_CammingAddon.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Camming/blob/main/GSBF_Camming/POUs/4_Control_Modules/CM_Servo_Camming/CM_Servo_CammingAddon.TcPOU)

## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
| ---- | ---- | -------- | -------------- | ----------- |
| `q_bCamInSync` | Output | `BOOL` | | CAM IN in sync > axis is coupled and cam is queued |
| `FB_init` | Method | `BOOL` | | Module initialization, set initial data, set interface connection to base CM. |
| `m_CamIn` | Method | `` | | Activates a master-slave coupling (by a cam-table coupling).
Uses the Beckhoff library function MC_CamIn_V2 
Returns TRUE if cam-coupling was succesful |
| `m_CamScale` | Method | `` | | Set new scale and/or offset for an active coupling by cam-table.
Uses the Beckhoff library function MC_CamScaling_V2 
Returns TRUE if scale adjustment was succesful |
| `m_Main` | Method | `` | | Main method of the AddOn Control Module |
| `p_itfAxis` | Property | `ITF_CM_Encoder_Base` | |  |

## Description

This CM is an AddOn. This CM must be used together with a CM_ServoX.
This CM adds the functionality to a CM_ServoX to use camming functions.

## Declaration

```st
(* This CM is an AddOn. This CM must be used together with a CM_ServoX.
This CM adds the functionality to a CM_ServoX to use camming functions.*)
FUNCTION_BLOCK CM_Servo_CammingAddon EXTENDS FB_Base IMPLEMENTS ITF_CM_ServoAddOn
VAR_OUTPUT
	q_bCamInSync						: BOOL;												// CAM IN in sync > axis is coupled and cam is queued
END_VAR
VAR
	s_itfMaster							: ITF_CM_Encoder_base;
	s_itfAxis							: ITF_CM_Encoder_base;
	
	{attribute 'tc_no_symbol'}            
	s_fbCamIn							: MC_CamIn_V2;
	{attribute 'tc_no_symbol'}            
	s_stCamInScaling 					: ST_CamScalingData;
	{attribute 'tc_no_symbol'}            
 	s_stCamInOptions 					: ST_CamInOptions_V2;
                                          
	{attribute 'tc_no_symbol'}            
	s_fbCamScale						: MC_CamScaling_V2;
	{attribute 'tc_no_symbol'}            
	s_stCamScaleScaling 				: ST_CamScalingData;
	{attribute 'tc_no_symbol'}            
	s_stCamScaleOptions 				: ST_CamScalingOptions_V2;
END_VAR
```

## Outputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `q_bCamInSync` | `BOOL` | `` | CAM IN in sync > axis is coupled and cam is queued |

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_itfMaster` | `ITF_CM_Encoder_base` | `` |  |
| `s_itfAxis` | `ITF_CM_Encoder_base` | `` |  |
| `s_fbCamIn` | `MC_CamIn_V2` | `` |  |
| `s_stCamInScaling` | `ST_CamScalingData` | `` |  |
| `s_stCamInOptions` | `ST_CamInOptions_V2` | `` |  |
| `s_fbCamScale` | `MC_CamScaling_V2` | `` |  |
| `s_stCamScaleScaling` | `ST_CamScalingData` | `` |  |
| `s_stCamScaleOptions` | `ST_CamScalingOptions_V2` | `` |  |

## Methods

| Name | Returns |
| ---- | ------- |
| `_m_CallMCFunctions` | `` |
| `FB_init` | `BOOL` |
| `m_CamIn` | `` |
| `m_CamScale` | `` |
| `m_Main` | `` |

## Properties

| Name | Type |
| ---- | ---- |
| `p_itfAxis` | `ITF_CM_Encoder_Base` |
