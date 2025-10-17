[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/Calc Motion Functions/F_fCalcShortestStopPosition.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/Calc%20Motion%20Functions/F_fCalcShortestStopPosition.TcPOU)

# F_fCalcShortestStopPosition (FUNCTION)

## Class Diagram

```mermaid
classDiagram
    class F_fCalcShortestStopPosition {
        +i_fActualSpeed
        +i_fActualAcceleration
        +i_fActualPosition
        +i_fDeceleration
        +i_fJerk
        +i_fTolerance
    }
```

## Total Members Overview

| Name | Type | Member Type | Description |
| ---- | ---- | ----------- | ----------- |
| `i_fActualSpeed` |`LREAL`| Input | Actual speed, must be constant |
| `i_fActualAcceleration` |`LREAL`| Input |  |
| `i_fActualPosition` |`LREAL`| Input | Actual position |
| `i_fDeceleration` |`LREAL`| Input | Deceleration [>0] |
| `i_fJerk` |`LREAL`| Input | Jerk [>0] |
| `i_fTolerance` |`LREAL`| Input | Extra tolerance to avoid moving backwards |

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
