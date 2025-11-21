[Home](Home) · [POUs](POUs) · [GSBF_FlyingSaw](GSBF_FlyingSaw-library)

# CM_Servo_FlyingSawAddon (FUNCTION_BLOCK)

Source: [GSBF_FlyingSaw/POUs/4_Control_Modules/CM_Servo_FlyingSaw/CM_Servo_FlyingSawAddon.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_FlyingSaw/blob/main/GSBF_FlyingSaw/POUs/4_Control_Modules/CM_Servo_FlyingSaw/CM_Servo_FlyingSawAddon.TcPOU)

## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
| ---- | ---- | -------- | -------------- | ----------- |
| `FB_init` | Method | `BOOL` | | Module initialization, set initial data, set interface connection to base CM. |
| `m_GearInPos` | Method | `` | | Couples the slave (at a set position) to the master (at a set position).
Uses the Beckhoff library function MC_GearInPos 
Returns TRUE if coupling was succesful |
| `m_GearInSpeed` | Method | `` | | Couples the slave (at a set speed) to the master (at a set speed).
Uses the Beckhoff library function MC_GearInVelo 
Returns TRUE if coupling was succesful |
| `m_Main` | Method | `` | | Main method of the AddOn Control Module |
| `p_itfAxis` | Property | `ITF_CM_Encoder_Base` | |  |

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
	s_itfMaster							: ITF_CM_Encoder_base;
	s_itfAxis							: ITF_CM_Encoder_base;
	
	{attribute 'tc_no_symbol'}            
	s_fbGearInPos						: MC_GearInPos;
	{attribute 'tc_no_symbol'}            
	s_fbGearInVelo						: MC_GearInVelo;
END_VAR
```

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_itfMaster` | `ITF_CM_Encoder_base` | `` |  |
| `s_itfAxis` | `ITF_CM_Encoder_base` | `` |  |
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
| `p_itfAxis` | `ITF_CM_Encoder_Base` |
