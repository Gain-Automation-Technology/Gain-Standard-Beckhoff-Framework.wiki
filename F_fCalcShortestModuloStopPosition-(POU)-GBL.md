[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/Calc Motion Functions/F_fCalcShortestModuloStopPosition.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/Calc%20Motion%20Functions/F_fCalcShortestModuloStopPosition.TcPOU)

# F_fCalcShortestModuloStopPosition (FUNCTION)

## Class Diagram

```mermaid
classDiagram
    class F_fCalcShortestModuloStopPosition {
        +i_fActualSpeed
        +i_fActualAcceleration
        +i_fActualPosition
        +i_fDeceleration
        +i_fJerk
        +i_fModuloFactor
        +i_fTimeDelay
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
| `i_fModuloFactor` |`LREAL`| Input | Modulo factor of the axis |
| `i_fTimeDelay` |`LREAL`| Input | Extra tolerance to avoid moving backwards by timing difference |

## Description

Calculates the shortest modulo position a servo axis can stop with the given deceleration and jerk.
The axis must run at constant speed.
Return value is the calculated closest stop position.

## Declaration

```st
(* Calculates the shortest modulo position a servo axis can stop with the given deceleration and jerk.
The axis must run at constant speed.
Return value is the calculated closest stop position. *)
FUNCTION F_fCalcShortestModuloStopPosition : LREAL
VAR_INPUT
	i_fActualSpeed 						: LREAL;	// Actual speed, must be constant 
	i_fActualAcceleration				: LREAL;
	i_fActualPosition 					: LREAL;	//Actual position

	i_fDeceleration 					: LREAL;	// Deceleration [>0] 
	i_fJerk 							: LREAL;	// Jerk [>0] 
	i_fModuloFactor						: LREAL;	// Modulo factor of the axis
	i_fTimeDelay						: LREAL := 50;	// Extra tolerance to avoid moving backwards by timing difference
END_VAR
VAR
	s_fCalculatedTolerance				: LREAL;	// Calculated tolerance for timing difference (50ms compensation for 5ms task = 1/3 gap)
	s_fCalculatedStopPosition			: LREAL;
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
| `i_fModuloFactor` | `LREAL` | `` | Modulo factor of the axis |
| `i_fTimeDelay` | `LREAL` | `50` | Extra tolerance to avoid moving backwards by timing difference |

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_fCalculatedTolerance` | `LREAL` | `` | Calculated tolerance for timing difference (50ms compensation for 5ms task = 1/3 gap) |
| `s_fCalculatedStopPosition` | `LREAL` | `` |  |
