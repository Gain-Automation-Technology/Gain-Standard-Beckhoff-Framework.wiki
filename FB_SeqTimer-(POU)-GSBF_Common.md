[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

# FB_SeqTimer (FUNCTION_BLOCK)

Source: [GSBF_Common/POUs/5_Auxiliary/Sequence/FB_SeqTimer.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/Sequence/FB_SeqTimer.TcPOU)

## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
| ---- | ---- | -------- | -------------- | ----------- |
| `i_nSeq` | Input | `INT` | | Current Sequencer state |
| `q_tmStepTime` | Output | `TIME` | | Step active time |
| `q_bEntry` | Output | `BOOL` | | 1st time step active (Entry) |
| `m_Main` | Method | `` | | Main method of the FB. |
| `p_sInstancePath` | Property | `T_MaxString` | FB_Base |  |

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
