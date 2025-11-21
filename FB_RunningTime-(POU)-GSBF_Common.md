[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

# FB_RunningTime (FUNCTION_BLOCK)

Source: [GSBF_Common/POUs/5_Auxiliary/Statistics/FB_RunningTime.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/Statistics/FB_RunningTime.TcPOU)

## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
| ---- | ---- | -------- | -------------- | ----------- |
| `i_bCmdReset` | Input | `BOOL` | | Request reset running hours |
| `i_bStaRunning` | Input | `BOOL` | | Status running (enable counting) |
| `q_nRunningHours` | Output | `DINT` | | Actual running hours |
| `q_nRunningMinutes` | Output | `DINT` | | Actual running minuts |
| `q_nRunningSeconds` | Output | `DINT` | | Actual running seconds |
| `m_Main` | Method | `` | | Main method of the FB |
| `p_sInstancePath` | Property | `T_MaxString` | FB_Base |  |

## Description

Counts the total number of seconds, minuts and hours that an object has been running.
Accuracy in seconds.
The total number of running hours, minuts and seconds can be reset.

## Declaration

```st
(* Counts the total number of seconds, minuts and hours that an object has been running.
Accuracy in seconds.
The total number of running hours, minuts and seconds can be reset. *)
FUNCTION_BLOCK FB_RunningTime EXTENDS FB_Base
VAR_INPUT
	i_bCmdReset					: BOOL;   	// Request reset running hours
	i_bStaRunning				: BOOL;   	// Status running (enable counting)
END_VAR

VAR_OUTPUT
	q_nRunningHours				: DINT;		// Actual running hours
	q_nRunningMinutes			: DINT;		// Actual running minuts
	q_nRunningSeconds			: DINT;		// Actual running seconds
END_VAR

VAR
	s_nRunningHours				: DINT := 0;
	s_nSecondCount				: DINT := 0;
	s_nSystemTime				: DINT := 0;
	s_nSystemTimeOld			: DINT := 0;
END_VAR
```

## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_bCmdReset` | `BOOL` | `` | Request reset running hours |
| `i_bStaRunning` | `BOOL` | `` | Status running (enable counting) |

## Outputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `q_nRunningHours` | `DINT` | `` | Actual running hours |
| `q_nRunningMinutes` | `DINT` | `` | Actual running minuts |
| `q_nRunningSeconds` | `DINT` | `` | Actual running seconds |

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_nRunningHours` | `DINT` | `0` |  |
| `s_nSecondCount` | `DINT` | `0` |  |
| `s_nSystemTime` | `DINT` | `0` |  |
| `s_nSystemTimeOld` | `DINT` | `0` |  |

## Methods

| Name | Returns |
| ---- | ------- |
| `m_Main` | `` |
