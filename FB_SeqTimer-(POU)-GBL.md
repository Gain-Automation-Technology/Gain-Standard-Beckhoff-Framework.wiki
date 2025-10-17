[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/Sequence/FB_SeqTimer.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/Sequence/FB_SeqTimer.TcPOU)

# FB_SeqTimer (FUNCTION_BLOCK)

## Description

The FunctionBlock FB_SeqTimer is used as a timer that keeps track of the time a step is active.
As an input the FB receives the current sequencer state.
As an output the FB gives the active step time and a boolean whether the step is active for the first time.

## Declaration

```st
(* The FunctionBlock FB_SeqTimer is used as a timer that keeps track of the time a step is active.
As an input the FB receives the current sequencer state.
As an output the FB gives the active step time and a boolean whether the step is active for the first time. *)
FUNCTION_BLOCK FB_SeqTimer EXTENDS FB_Base
VAR_INPUT
	i_nSeq		: INT;		// Current Sequencer state 
END_VAR
VAR_OUTPUT
	q_tmStepTime: TIME;		// Step active time 
	q_bEntry	: BOOL;		// 1st time step active (Entry) 
END_VAR
VAR
	s_nOldSeq	: INT := -1;
	s_tonSeq	: TON;
END_VAR
```

## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_nSeq` | `INT` | `` | Current Sequencer state |

## Outputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `q_tmStepTime` | `TIME` | `` | Step active time |
| `q_bEntry` | `BOOL` | `` | 1st time step active (Entry) |

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_nOldSeq` | `INT` | `-1` |  |
| `s_tonSeq` | `TON` | `` |  |

## Methods

| Name | Returns |
| ---- | ------- |
| `m_Main` | `` |
