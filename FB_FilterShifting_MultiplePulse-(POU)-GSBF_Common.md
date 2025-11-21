[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

# FB_FilterShifting_MultiplePulse (FUNCTION_BLOCK)

Source: [GSBF_Common/POUs/5_Auxiliary/Filters/FB_FilterShifting_MultiplePulse.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/Filters/FB_FilterShifting_MultiplePulse.TcPOU)

## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
| ---- | ---- | -------- | -------------- | ----------- |
| `i_bValue` | Input | `BOOL` | | Unfiltered input value |
| `i_tmShift` | Input | `TIME` | | Signal shift time |
| `i_bCmdResetError` | Input | `BOOL` | | Reset errors |
| `q_bValueFiltered` | Output | `BOOL` | | Filtered output value |
| `q_bErrTooManyPulses` | Output | `BOOL` | | More pulses detected than positions in array available. |

## Description

Filter the value by shifting the signal in time

## Declaration

```st
(* Filter the value by shifting the signal in time *)
FUNCTION_BLOCK FB_FilterShifting_MultiplePulse
VAR_INPUT
	i_bValue			: BOOL;		// Unfiltered input value
	i_tmShift			: TIME;		// Signal shift time
	i_bCmdResetError	: BOOL;		// Reset errors
END_VAR
VAR_OUTPUT
	q_bValueFiltered	: BOOL;		// Filtered output value
	q_bErrTooManyPulses	: BOOL;		// More pulses detected than positions in array available.
END_VAR
VAR
	s_bStaStartedSet	: BOOL;
	s_bStaShiftValue	: BOOL;
	s_nActTime			: ULINT;
	s_nShiftTimeStart	: ARRAY[0..c_nArraySize] OF ULINT;
	s_nShiftTimeEnd		: ARRAY[0..c_nArraySize] OF ULINT;
	s_nShiftState		: ARRAY[0..c_nArraySize] OF INT; // 0= Unknown, 1= Not Executed, 2= Busy, 3= Done 
	s_nIndexSet			: INT; // Index for setting values in arrays
	s_nIndexRead		: INT; // Index for reading values in arrays
END_VAR
VAR CONSTANT
	c_nArraySize		: INT := 10;
END_VAR
```

## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_bValue` | `BOOL` | `` | Unfiltered input value |
| `i_tmShift` | `TIME` | `` | Signal shift time |
| `i_bCmdResetError` | `BOOL` | `` | Reset errors |

## Outputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `q_bValueFiltered` | `BOOL` | `` | Filtered output value |
| `q_bErrTooManyPulses` | `BOOL` | `` | More pulses detected than positions in array available. |

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_bStaStartedSet` | `BOOL` | `` |  |
| `s_bStaShiftValue` | `BOOL` | `` |  |
| `s_nActTime` | `ULINT` | `` |  |
| `s_nShiftTimeStart` | `ARRAY[0..c_nArraySize] OF ULINT` | `` |  |
| `s_nShiftTimeEnd` | `ARRAY[0..c_nArraySize] OF ULINT` | `` |  |
| `s_nShiftState` | `ARRAY[0..c_nArraySize] OF INT` | `` | 0= Unknown, 1= Not Executed, 2= Busy, 3= Done |
| `s_nIndexSet` | `INT` | `` | Index for setting values in arrays |
| `s_nIndexRead` | `INT` | `` | Index for reading values in arrays |
| `c_nArraySize` | `INT` | `10` |  |
