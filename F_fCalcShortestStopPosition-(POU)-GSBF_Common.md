[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

# F_fCalcShortestStopPosition (FUNCTION)

Source: [GSBF_Common/POUs/5_Auxiliary/Calc%20Motion%20Functions/F_fCalcShortestStopPosition.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/Calc%20Motion%20Functions/F_fCalcShortestStopPosition.TcPOU)

## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
| ---- | ---- | -------- | -------------- | ----------- |
| `i_fActualSpeed` | Input | `LREAL` | | Actual speed, must be constant |
| `i_fActualAcceleration` | Input | `LREAL` | |  |
| `i_fActualPosition` | Input | `LREAL` | | Actual position |
| `i_fDeceleration` | Input | `LREAL` | | Deceleration [>0] |
| `i_fJerk` | Input | `LREAL` | | Jerk [>0] |
| `i_fTolerance` | Input | `LREAL` | | Extra tolerance to avoid moving backwards |

## Description

This function calculates the shortest position a servo axis can stop with the given deceleration and jerk.
The axis must run at constant speed.
Return value is the calculated closest stop position.

## Declaration

```st
(* This function calculates the shortest position a servo axis can stop with the given deceleration and jerk.
The axis must run at constant speed.
Return value is the calculated closest stop position. *)
FUNCTION F_fCalcShortestStopPosition : LREAL
VAR_INPUT
	i_fActualSpeed 				: LREAL;	// Actual speed, must be constant 
	i_fActualAcceleration		: LREAL;
	i_fActualPosition 			: LREAL;	//Actual position

	i_fDeceleration 			: LREAL;	// Deceleration [>0] 
	i_fJerk 					: LREAL;	// Jerk [>0] 
	i_fTolerance				: LREAL;	// Extra tolerance to avoid moving backwards
END_VAR
VAR
	s_fCalculatedStopDistance	: LREAL;
	s_fCalculatedStopTime		: LREAL;
END_VAR
```

## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_fActualSpeed` | `LREAL` | `` | Actual speed, must be constant |
| `i_fActualAcceleration` | `LREAL` | `` |  |
| `i_fActualPosition` | `LREAL` | `` | Actual position |
| `i_fDeceleration` | `LREAL` | `` | Deceleration [>0] |
| `i_fJerk` | `LREAL` | `` | Jerk [>0] |
| `i_fTolerance` | `LREAL` | `` | Extra tolerance to avoid moving backwards |

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_fCalculatedStopDistance` | `LREAL` | `` |  |
| `s_fCalculatedStopTime` | `LREAL` | `` |  |
