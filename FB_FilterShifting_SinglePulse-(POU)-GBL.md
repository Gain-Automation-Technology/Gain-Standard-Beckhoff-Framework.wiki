[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/Filters/FB_FilterShifting_SinglePulse.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/Filters/FB_FilterShifting_SinglePulse.TcPOU)

# FB_FilterShifting_SinglePulse (FUNCTION_BLOCK)

## Class Diagram

```mermaid
classDiagram
    class FB_FilterShifting_SinglePulse {
        +i_bValue
        +i_tmShift
        +q_bValueFiltered
    }
```

## Total Members Overview

| Name | Type | Member Type | Description |
| ---- | ---- | ----------- | ----------- |
| `i_bValue` |`BOOL`| Input | Unfiltered input value |
| `i_tmShift` |`TIME`| Input | Signal shift time |
| `q_bValueFiltered` |`BOOL`| Output | Filtered output value |

## Description

Filter the value by shifting the signal in time

## Declaration

```st
(* Filter the value by shifting the signal in time *)
FUNCTION_BLOCK FB_FilterShifting_SinglePulse
VAR_INPUT
	i_bValue			: BOOL;		// Unfiltered input value
	i_tmShift			: TIME;		// Signal shift time
END_VAR
VAR_OUTPUT
	q_bValueFiltered	: BOOL;		// Filtered output value
END_VAR
VAR
	s_bValueShiftPrev	: BOOL;
	s_nActTime			: ULINT;
	s_nShiftTimeStart	: ULINT;
	s_nShiftTimeEnd		: ULINT;
END_VAR
```

## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_bValue` | `BOOL` | `` | Unfiltered input value |
| `i_tmShift` | `TIME` | `` | Signal shift time |

## Outputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `q_bValueFiltered` | `BOOL` | `` | Filtered output value |

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_bValueShiftPrev` | `BOOL` | `` |  |
| `s_nActTime` | `ULINT` | `` |  |
| `s_nShiftTimeStart` | `ULINT` | `` |  |
| `s_nShiftTimeEnd` | `ULINT` | `` |  |
