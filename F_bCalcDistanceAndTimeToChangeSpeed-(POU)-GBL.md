[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/Calc Motion Functions/F_bCalcDistanceAndTimeToChangeSpeed.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/Calc%20Motion%20Functions/F_bCalcDistanceAndTimeToChangeSpeed.TcPOU)

# F_bCalcDistanceAndTimeToChangeSpeed (FUNCTION)

## Class Diagram

```mermaid
classDiagram
    class F_bCalcDistanceAndTimeToChangeSpeed {
        +i_fV1
        +i_fA1
        +i_fV2
        +i_fAcc
        +i_fDec
        +i_fJerk
        +q_fDistance
        +q_tTime
    }
```

## Total Members Overview

| Name | Type | Member Type | Description |
| ---- | ---- | ----------- | ----------- |
| `i_fV1` |`LREAL`| Input | Start speed v1[<0, =0, >0] |
| `i_fA1` |`LREAL`| Input | Start Acceleration |
| `i_fV2` |`LREAL`| Input | End speed v2 [<0, =0, >0] mit v1<>v2 |
| `i_fAcc` |`LREAL`| Input | Acceleration [>0] |
| `i_fDec` |`LREAL`| Input | Deceleration [>0] |
| `i_fJerk` |`LREAL`| Input | Jerk [>0] |
| `q_fDistance` |`LREAL`| Output | Calculated distance |
| `q_tTime` |`LREAL`| Output | Calculated time |

## Description

This function calculates the distance and time needed to change speed.
Parameters are correct when:
- V1 <> V2
- V1 AND V2 >= 0
- Acceleration, deceleration and jerk > 0
Return value:
- FALSE => Incorect input parameters
- TRUE => Correct input parametes

## Declaration

```st
(* This function calculates the distance and time needed to change speed.
Parameters are correct when:
- V1 <> V2
- V1 AND V2 >= 0
- Acceleration, deceleration and jerk > 0
Return value:
- FALSE => Incorect input parameters
- TRUE => Correct input parametes *)
FUNCTION F_bCalcDistanceAndTimeToChangeSpeed : BOOL
VAR_INPUT
	i_fV1 : LREAL;			// Start speed v1[<0, =0, >0] 
	i_fA1 : LREAL;			// Start Acceleration

	i_fV2 : LREAL;			// End speed v2 [<0, =0, >0] mit v1<>v2
	i_fAcc : LREAL;			// Acceleration [>0] 
	i_fDec : LREAL;			// Deceleration [>0] 
	i_fJerk : LREAL;		// Jerk [>0] 
END_VAR
VAR_OUTPUT
	q_fDistance	:	LREAL;	// Calculated distance
	q_tTime		:	LREAL;	// Calculated time
END_VAR
VAR
	s_ft0		: LREAL;
	s_ft1		: LREAL;
	s_ft2		: LREAL;	// Time jerk control start of move
	s_ft3		: LREAL;	// Time constant Acceleration
	s_ft4		: LREAL;	// Time jerk control end of move

	s_fv0		: LREAL;
	s_fv1		: LREAL;
	s_fv2		: LREAL;	// Speed difference start jerk control
	s_fv3		: LREAL;	// Speed difference constant acceleration
	s_fv4		: LREAL;	// Speed difference end jerk control

	s_fp0		: LREAL;
	s_fp1		: LREAL;
	s_fp2		: LREAL;	// Position difference start jerk control
	s_fp3		: LREAL;	// Position difference constant acceleration
	s_fp4		: LREAL;	// Position difference end jerk control

	
	s_fV		: LREAL;
	s_fA		: LREAL;
	s_fAStart	: LREAL;
	s_fJ		: LREAL;
	s_fCheckV	: LREAL;
	s_fVJerk	: LREAL;
	s_fVTop		: LREAL;
END_VAR
```

## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_fV1` | `LREAL` | `` | Start speed v1[<0, =0, >0] |
| `i_fA1` | `LREAL` | `` | Start Acceleration |
| `i_fV2` | `LREAL` | `` | End speed v2 [<0, =0, >0] mit v1<>v2 |
| `i_fAcc` | `LREAL` | `` | Acceleration [>0] |
| `i_fDec` | `LREAL` | `` | Deceleration [>0] |
| `i_fJerk` | `LREAL` | `` | Jerk [>0] |

## Outputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `q_fDistance` | `LREAL` | `` | Calculated distance |
| `q_tTime` | `LREAL` | `` | Calculated time |

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_ft0` | `LREAL` | `` |  |
| `s_ft1` | `LREAL` | `` |  |
| `s_ft2` | `LREAL` | `` | Time jerk control start of move |
| `s_ft3` | `LREAL` | `` | Time constant Acceleration |
| `s_ft4` | `LREAL` | `` | Time jerk control end of move |
| `s_fv0` | `LREAL` | `` |  |
| `s_fv1` | `LREAL` | `` |  |
| `s_fv2` | `LREAL` | `` | Speed difference start jerk control |
| `s_fv3` | `LREAL` | `` | Speed difference constant acceleration |
| `s_fv4` | `LREAL` | `` | Speed difference end jerk control |
| `s_fp0` | `LREAL` | `` |  |
| `s_fp1` | `LREAL` | `` |  |
| `s_fp2` | `LREAL` | `` | Position difference start jerk control |
| `s_fp3` | `LREAL` | `` | Position difference constant acceleration |
| `s_fp4` | `LREAL` | `` | Position difference end jerk control |
| `s_fV` | `LREAL` | `` |  |
| `s_fA` | `LREAL` | `` |  |
| `s_fAStart` | `LREAL` | `` |  |
| `s_fJ` | `LREAL` | `` |  |
| `s_fCheckV` | `LREAL` | `` |  |
| `s_fVJerk` | `LREAL` | `` |  |
| `s_fVTop` | `LREAL` | `` |  |
