[Home](Home) · [POUs](POUs) · [GBL_Camming](GBL_Camming-library)

Source: [GBL_Camming/POUs/4_Control_Modules/CM_Servo_Camming/CM_Servo_CammingAddon.TcPOU](https://github.com/Gain-Automation-Technology/GBL_Camming/blob/main/GBL_Camming/POUs/4_Control_Modules/CM_Servo_Camming/CM_Servo_CammingAddon.TcPOU)

# CM_Servo_CammingAddon (FUNCTION_BLOCK)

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
	s_itfMaster							: ITF_CM_Encoder;
	s_itfAxis							: ITF_CM_Encoder;
	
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
| `s_itfMaster` | `ITF_CM_Encoder` | `` |  |
| `s_itfAxis` | `ITF_CM_Encoder` | `` |  |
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
| `p_itfAxis` | `GBL.ITF_CM_Encoder_Base` |
