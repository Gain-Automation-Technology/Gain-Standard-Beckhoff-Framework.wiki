[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/Sequence/FB_SeqControl.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/Sequence/FB_SeqControl.TcPOU)

# FB_SeqControl (FUNCTION_BLOCK)

## Description

The FunctionBlock FB_SeqControl is used for controlling sequencers.
As input the FB takes whether to (re)start the sequencer, the actual step and the name of the actual step.
As output the FB gives a BOOL for when a sequencer is entering a step, exiting a step and a TIME with the time the step was active.

## Declaration

```st
(* The FunctionBlock FB_SeqControl is used for controlling sequencers.
As input the FB takes whether to (re)start the sequencer, the actual step and the name of the actual step.
As output the FB gives a BOOL for when a sequencer is entering a step, exiting a step and a TIME with the time the step was active. *)
FUNCTION_BLOCK FB_SeqControl EXTENDS FB_Base
VAR_INPUT
	i_bReqStart 			: BOOL;		// Request go to start step at rising edge
	i_rnActSeqStep 			: REFERENCE TO INT;
	i_sActSeqStep			: STRING;	// String value of requested step, only used for stephistory. Use {attribute 'to_string'} by ENUM of sequencesteps
END_VAR
VAR_OUTPUT
	q_bStaEntry 			: BOOL;	// First PLC cycle of the current step
	q_bStaExit				: BOOL;	// Last PLC cycle of the current step
	q_tmStepTime 			: TIME;	// Duration of the current step
	q_astSeqStepHistory		: ARRAY[1..c_nSizeOfStepHistory_Index] OF ST_SeqControl_History; // Step history; Index 1 is most current step, Index 10 is oldest step.
END_VAR
VAR 
	s_nActSeqStep 			: INT;
	s_nPrevSeqStep 			: INT;
	s_bReqStart_Done		: BOOL;
	s_bStaEntry				: BOOL;
	s_sSeqStep				: STRING;
	s_tonSeqTimer			: TON;
	s_nUpdateStepName		: INT;
END_VAR
VAR CONSTANT
	c_nSizeOfStepHistory_Index	: INT := 10;
END_VAR
```

## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_bReqStart` | `BOOL` | `` | Request go to start step at rising edge |
| `i_rnActSeqStep` | `REFERENCE TO INT` | `` |  |
| `i_sActSeqStep` | `STRING` | `` | String value of requested step, only used for stephistory. Use {attribute 'to_string'} by ENUM of sequencesteps |

## Outputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `q_bStaEntry` | `BOOL` | `` | First PLC cycle of the current step |
| `q_bStaExit` | `BOOL` | `` | Last PLC cycle of the current step |
| `q_tmStepTime` | `TIME` | `` | Duration of the current step |
| `q_astSeqStepHistory` | `ARRAY[1..c_nSizeOfStepHistory_Index] OF ST_SeqControl_History` | `` | Step history; Index 1 is most current step, Index 10 is oldest step. |

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_nActSeqStep` | `INT` | `` |  |
| `s_nPrevSeqStep` | `INT` | `` |  |
| `s_bReqStart_Done` | `BOOL` | `` |  |
| `s_bStaEntry` | `BOOL` | `` |  |
| `s_sSeqStep` | `STRING` | `` |  |
| `s_tonSeqTimer` | `TON` | `` |  |
| `s_nUpdateStepName` | `INT` | `` |  |
| `c_nSizeOfStepHistory_Index` | `INT` | `10` |  |

## Methods

| Name | Returns |
| ---- | ------- |
| `_m_LoggingToLocalArray` | `` |
| `_m_LoggingToLogger` | `` |
| `m_Main` | `` |
| `m_ReqStep` | `` |

## Properties

| Name | Type |
| ---- | ---- |
| `p_bStaError` | `` |
| `p_bStaFinished` | `` |
| `p_bStaIdle` | `` |
