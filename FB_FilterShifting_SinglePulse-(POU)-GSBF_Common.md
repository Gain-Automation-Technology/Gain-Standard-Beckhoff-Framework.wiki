[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

# FB_FilterShifting_SinglePulse (FUNCTION_BLOCK)

Source: [GSBF_Common/POUs/5_Auxiliary/Filters/FB_FilterShifting_SinglePulse.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/Filters/FB_FilterShifting_SinglePulse.TcPOU)

## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
| ---- | ---- | -------- | -------------- | ----------- |
| `i_bValue` | Input | `BOOL` | | Unfiltered input value |
| `i_tmShift` | Input | `TIME` | | Signal shift time |
| `q_bValueFiltered` | Output | `BOOL` | | Filtered output value |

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
