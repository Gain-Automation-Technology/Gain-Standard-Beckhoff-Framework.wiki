[Home](Home) · [POUs](POUs) · [GBL_FlyingSaw](GBL_FlyingSaw-library)

Source: [GBL_FlyingSaw/POUs/4_Control_Modules/CM_Servo_FlyingSaw/CM_Servo_FlyingSawAddon.TcPOU](https://github.com/Gain-Automation-Technology/GBL_FlyingSaw/blob/main/GBL_FlyingSaw/POUs/4_Control_Modules/CM_Servo_FlyingSaw/CM_Servo_FlyingSawAddon.TcPOU)

# CM_Servo_FlyingSawAddon (FUNCTION_BLOCK)

## Description

This CM is an AddOn. This CM must be used together with a CM_ServoX.
This CM adds the functionality to a CM_ServoX to use flying saw functions.

## Declaration

```st
(* This CM is an AddOn. This CM must be used together with a CM_ServoX.
This CM adds the functionality to a CM_ServoX to use flying saw functions.*)
FUNCTION_BLOCK CM_Servo_FlyingSawAddon EXTENDS FB_Base IMPLEMENTS ITF_CM_ServoAddOn
VAR_OUTPUT
END_VAR
VAR
	s_itfMaster							: ITF_CM_Encoder;
	s_itfAxis							: ITF_CM_Encoder;
	
	{attribute 'tc_no_symbol'}            
	s_fbGearInPos						: MC_GearInPos;
	{attribute 'tc_no_symbol'}            
	s_fbGearInVelo						: MC_GearInVelo;
END_VAR
```

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_itfMaster` | `ITF_CM_Encoder` | `` |  |
| `s_itfAxis` | `ITF_CM_Encoder` | `` |  |
| `s_fbGearInPos` | `MC_GearInPos` | `` |  |
| `s_fbGearInVelo` | `MC_GearInVelo` | `` |  |

## Methods

| Name | Returns |
| ---- | ------- |
| `_m_CallMCFunctions` | `` |
| `FB_init` | `BOOL` |
| `m_GearInPos` | `` |
| `m_GearInSpeed` | `` |
| `m_Main` | `` |

## Properties

| Name | Type |
| ---- | ---- |
| `p_itfAxis` | `GBL.ITF_CM_Encoder_Base` |
