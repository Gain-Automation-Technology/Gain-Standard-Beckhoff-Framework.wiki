[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/Timers/FB_TOF_Retentive.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/Timers/FB_TOF_Retentive.TcPOU)

# FB_TOF_Retentive (FUNCTION_BLOCK)

## Description

The FunctionBlock FB_TOF_Retentive works as an retentive OFF-delay timer. 
This means if when i_bIN changes from true to false, the timer stops timing but elapsed time is not reset to zero, in contrast to a normal TOF-timer

## Declaration

```st
(* The FunctionBlock FB_TOF_Retentive works as an retentive OFF-delay timer. 
This means if when i_bIN changes from true to false, the timer stops timing but elapsed time is not reset to zero, in contrast to a normal TOF-timer *)
FUNCTION_BLOCK FB_TOF_Retentive EXTENDS FB_Base
VAR_INPUT
	i_bIN			: BOOL;	(* Start Timer *)
	i_bReset		: BOOL;	(* Reset Timer *)
	i_tmPT			: TIME;	(* Total delay Time *)
END_VAR
VAR_OUTPUT
	q_bQ			: BOOL;	(* Output *)
	q_tmET			: TIME;	(* Time count *)
END_VAR
VAR
	s_fbGetCurTaskIdx : GETCURTASKINDEX;
	s_tmCycletime	: TIME;
END_VAR
```

## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_bIN` | `BOOL` | `` | Start Timer |
| `i_bReset` | `BOOL` | `` | Reset Timer |
| `i_tmPT` | `TIME` | `` | Total delay Time |

## Outputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `q_bQ` | `BOOL` | `` | Output |
| `q_tmET` | `TIME` | `` | Time count |

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_fbGetCurTaskIdx` | `GETCURTASKINDEX` | `` |  |
| `s_tmCycletime` | `TIME` | `` |  |

## Methods

| Name | Returns |
| ---- | ------- |
| `m_Main` | `` |
