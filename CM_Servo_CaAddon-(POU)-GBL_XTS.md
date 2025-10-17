[Home](Home) · [POUs](POUs) · [GBL_XTS](GBL_XTS-library)

Source: [GBL_XTS/POUs/4_Control_Modules/CM_Servo_CA/CM_Servo_CaAddon.TcPOU](https://github.com/Gain-Automation-Technology/GBL_XTS/blob/main/GBL_XTS/POUs/4_Control_Modules/CM_Servo_CA/CM_Servo_CaAddon.TcPOU)

# CM_Servo_CaAddon (FUNCTION_BLOCK)

## Description

This CM is an AddOn. This CM must be used together with a CM_ServoX.
This CM adds the functionality to a CM_ServoX to use Collision Avoidance functions.

## Declaration

```st
(* This CM is an AddOn. This CM must be used together with a CM_ServoX.
This CM adds the functionality to a CM_ServoX to use Collision Avoidance functions.*)
FUNCTION_BLOCK CM_Servo_CaAddon EXTENDS FB_Base IMPLEMENTS ITF_CM_ServoAddOn, ITF_CM_Servo_CA_Addon
VAR_OUTPUT
END_VAR
VAR
	s_itfEncoder						: ITF_CM_Encoder;
	s_itfServo							: ITF_CM_ServoBase;
	s_itfMaster							: ITF_CM_Encoder;
	
	s_rAxesGroupRef						: REFERENCE TO AXES_GROUP_REF;
	
	{attribute 'tc_no_symbol'}            
	s_fbHaltCA							: MC_HaltCA;						// Halt with collision avoidance
	{attribute 'tc_no_symbol'}      	      
	s_fbMoveAbsoluteCA1					: MC_MoveAbsoluteCA;				// Move absolute collision avoidance
	{attribute 'tc_no_symbol'}      	      
	s_fbMoveAbsoluteCA2					: MC_MoveAbsoluteCA;				// Move absolute collision avoidance
	{attribute 'tc_no_symbol'}      	      
	s_fbAddAxisToGroup					: MC_AddAxisToGroup;				// Add axis to motion group
                                    	
	//Flying saw commands           	
	{attribute 'tc_no_symbol'}      	      
	s_fbGearInPosCA						: MC_GearInPosCA;					// Gear in position (Flying Saw)
	
	s_bIgnoreAtPos						: BOOL;			
	s_bNCAtPosCA						: BOOL;
	s_bNCAtTargetPos					: BOOL;
	s_bStaInPosCA						: BOOL;
	
	s_fStaReqGap						: LREAL;
END_VAR
```

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_itfEncoder` | `ITF_CM_Encoder` | `` |  |
| `s_itfServo` | `ITF_CM_ServoBase` | `` |  |
| `s_itfMaster` | `ITF_CM_Encoder` | `` |  |
| `s_rAxesGroupRef` | `REFERENCE TO AXES_GROUP_REF` | `` |  |
| `s_fbHaltCA` | `MC_HaltCA` | `` | Halt with collision avoidance |
| `s_fbMoveAbsoluteCA1` | `MC_MoveAbsoluteCA` | `` | Move absolute collision avoidance |
| `s_fbMoveAbsoluteCA2` | `MC_MoveAbsoluteCA` | `` | Move absolute collision avoidance |
| `s_fbAddAxisToGroup` | `MC_AddAxisToGroup` | `` | Add axis to motion group |
| `s_fbGearInPosCA` | `MC_GearInPosCA` | `` | Gear in position (Flying Saw) |
| `s_bIgnoreAtPos` | `BOOL` | `` |  |
| `s_bNCAtPosCA` | `BOOL` | `` |  |
| `s_bNCAtTargetPos` | `BOOL` | `` |  |
| `s_bStaInPosCA` | `BOOL` | `` |  |
| `s_fStaReqGap` | `LREAL` | `` |  |

## Methods

| Name | Returns |
| ---- | ------- |
| `_m_CallMCFunctions` | `` |
| `m_AddAxisToGroup` | `BOOL` |
| `m_GearInPosCA` | `` |
| `m_HaltCA` | `` |
| `m_Main` | `` |
| `m_MoveAbsoluteCA` | `` |
| `m_UpdateAxisState` | `` |

## Properties

| Name | Type |
| ---- | ---- |
| `p_bStaInPosCA` | `= 'call'}` |
| `p_bStaInPosToleranceCA` | `= 'call'}` |
| `p_fStaReqGap` | `= 'call'}` |
| `p_itfAxis` | `ITF_CM_Encoder` |
