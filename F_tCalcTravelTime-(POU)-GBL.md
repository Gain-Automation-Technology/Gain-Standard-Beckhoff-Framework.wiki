[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/Calc Motion Functions/F_tCalcTravelTime.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/Calc%20Motion%20Functions/F_tCalcTravelTime.TcPOU)

# F_tCalcTravelTime (FUNCTION)

## Class Diagram

```mermaid
classDiagram
    class F_tCalcTravelTime {
        +i_fVelocity
        +i_fDistance
        +i_fAcceleration
        +i_fJerk
    }
```

## Total Members Overview

| Name | Type | Member Type | Description |
| ---- | ---- | ----------- | ----------- |
| `i_fVelocity` |`LREAL`| Input | Mandatory value |
| `i_fDistance` |`LREAL`| Input | Mandatory value |
| `i_fAcceleration` |`LREAL`| Input | If not avaliable set to zero |
| `i_fJerk` |`LREAL`| Input | if not avaliable set to zero |

## Description

Calculate the travel time for a certain distance.
solve t for a certain distance s .
Solve formula s = v.t + 1/2at^2 + 1/6jt^3.
Return value is the calculated travel time.

## Declaration

```st
(* Calculate the travel time for a certain distance.
solve t for a certain distance s .
Solve formula s = v.t + 1/2at^2 + 1/6jt^3.
Return value is the calculated travel time. *)
FUNCTION F_tCalcTravelTime : TIME
VAR_INPUT
	i_fVelocity		: LREAL;	// Mandatory value
	i_fDistance		: LREAL;	// Mandatory value
	i_fAcceleration	: LREAL;	// If not avaliable set to zero
	i_fJerk			: LREAL;	// if not avaliable set to zero
END_VAR
VAR
	s_stValue1	: ST_ComplexValue;
	s_stValue2	: ST_ComplexValue;
	s_stValue3	: ST_ComplexValue;

	s_fa		: LREAL;
	s_fb		: LREAL;
	s_fc		: LREAL;
	s_fd		: LREAL;
	s_fTime		: LREAL;
END_VAR
```

## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_fVelocity` | `LREAL` | `` | Mandatory value |
| `i_fDistance` | `LREAL` | `` | Mandatory value |
| `i_fAcceleration` | `LREAL` | `` | If not avaliable set to zero |
| `i_fJerk` | `LREAL` | `` | if not avaliable set to zero |

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_stValue1` | [ST_ComplexValue](ST_ComplexValue-%28DUT%29-GBL) | `` |  |
| `s_stValue2` | [ST_ComplexValue](ST_ComplexValue-%28DUT%29-GBL) | `` |  |
| `s_stValue3` | [ST_ComplexValue](ST_ComplexValue-%28DUT%29-GBL) | `` |  |
| `s_fa` | `LREAL` | `` |  |
| `s_fb` | `LREAL` | `` |  |
| `s_fc` | `LREAL` | `` |  |
| `s_fd` | `LREAL` | `` |  |
| `s_fTime` | `LREAL` | `` |  |
