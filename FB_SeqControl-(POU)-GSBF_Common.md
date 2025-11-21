[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

# FB_SeqControl (FUNCTION_BLOCK)

Source: [GSBF_Common/POUs/5_Auxiliary/Sequence/FB_SeqControl.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/Sequence/FB_SeqControl.TcPOU)

## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
| ---- | ---- | -------- | -------------- | ----------- |
| `i_bReqStart` | Input | `BOOL` | | Request go to start step at rising edge |
| `i_rnActSeqStep` | Input | `REFERENCE TO INT` | |  |
| `i_sActSeqStep` | Input | `STRING` | | String value of requested step, only used for stephistory. Use {attribute 'to_string'} by ENUM of sequencesteps |
| `m_getResult` | Method | `ITF_FB_SeqControl` | | Update the sequencer and get an interface to the sequencer
Call this method after te CASE structure
The interface can be uses as result of a procedure call |
| `m_Main` | Method | `` | | Main method of the FB. |
| `m_ReqStep` | Method | `` | | Method for changing actual step to requested step. |
| `m_SubSeq` | Method | `` | | Method for calling another method with a sequencer. Methode has to give back ITF_FB_SeqControl |
| `m_SubSeqOnError` | Method | `` | | Method for calling another method with a sequencer. Methode has to give back ITF_FB_SeqControl |
| `m_SubSeqOnReady` | Method | `` | | Method for calling another method with a sequencer. Methode has to give back ITF_FB_SeqControl |
| `m_Update` | Method | `` | | Update the logger
Call this method after te CASE structure |
| `p_bStaEntry` | Property | `BOOL` | | Entry of step is active, First pc scan a sequencer step is called |
| `p_bStaError` | Property | `BOOL` | | Error step is active |
| `p_bStaIdle` | Property | `BOOL` | | Idle step is active |
| `p_bStaReady` | Property | `BOOL` | | Ready step is active |
| `p_nActStep` | Property | `INT` | | Active step number |
| `p_rstaHistory` | Property | `REFERENCE TO ARRAY[1..10] OF T_MaxString` | | History information of the last 10 steps |
| `p_sActStep` | Property | `T_MaxString` | | Active step name |
| `p_tmStepTime` | Property | `TIME` | | Active step time |
| `p_sInstancePath` | Property | `T_MaxString` | FB_Base |  |

## Description

The FunctionBlock FB_SeqControl is used for controlling sequencers.
As input the FB takes whether to (re)start the sequencer, the actual step and the name of the actual step.
As output the FB gives a BOOL for when a sequencer is entering a step, exiting a step and a TIME with the time the step was active.

## Declaration

```st
(* The FunctionBlock FB_SeqControl is used for controlling sequencers.
As input the FB takes whether to (re)start the sequencer, the actual step and the name of the actual step.
As output the FB gives a BOOL for when a sequencer is entering a step, exiting a step and a TIME with the time the step was active. *)
FUNCTION_BLOCK FB_SeqControl EXTENDS FB_Base IMPLEMENTS ITF_FB_SeqControl
VAR_INPUT
	i_bReqStart 			: BOOL;		// Request go to start step at rising edge
	i_rnActSeqStep 			: REFERENCE TO INT;
	i_sActSeqStep			: STRING;	// String value of requested step, only used for stephistory. Use {attribute 'to_string'} by ENUM of sequencesteps
END_VAR
VAR_OUTPUT
END_VAR
VAR 
	s_nPrevSeqStep 			: INT;
	s_bReqStart_Done		: BOOL;
	s_bStaEntry				: BOOL;
	s_bEntrySetByMain		: BOOL;
	s_bEntrySetByUpdate		: BOOL;
	s_sActLogStep			: T_MaxString;
	s_sPrevLogStep			: T_MaxString;
	s_sLogHint				: T_MaxString;
	s_nPrevLogStep			: INT;
	s_tmPrevLogStepTime		: TIME;
	s_nActLogStep			: INT;
	s_bForceLogging			: BOOL;
	s_tonSeqTimer			: TON;
	s_asSeqStepHistory		: ARRAY[1..c_nSizeOfStepHistory_Index] OF T_MaxString; // Step history; Index 1 is most current step, Index 10 is oldest step.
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

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_nPrevSeqStep` | `INT` | `` |  |
| `s_bReqStart_Done` | `BOOL` | `` |  |
| `s_bStaEntry` | `BOOL` | `` |  |
| `s_bEntrySetByMain` | `BOOL` | `` |  |
| `s_bEntrySetByUpdate` | `BOOL` | `` |  |
| `s_sActLogStep` | `T_MaxString` | `` |  |
| `s_sPrevLogStep` | `T_MaxString` | `` |  |
| `s_sLogHint` | `T_MaxString` | `` |  |
| `s_nPrevLogStep` | `INT` | `` |  |
| `s_tmPrevLogStepTime` | `TIME` | `` |  |
| `s_nActLogStep` | `INT` | `` |  |
| `s_bForceLogging` | `BOOL` | `` |  |
| `s_tonSeqTimer` | `TON` | `` |  |
| `s_asSeqStepHistory` | `ARRAY[1..c_nSizeOfStepHistory_Index] OF T_MaxString` | `` | Step history; Index 1 is most current step, Index 10 is oldest step. |
| `c_nSizeOfStepHistory_Index` | `INT` | `10` |  |

## Methods

| Name | Returns |
| ---- | ------- |
| `_m_LoggingToLocalArray` | `` |
| `_m_LoggingToLogger` | `` |
| `m_getResult` | `ITF_FB_SeqControl` |
| `m_Main` | `` |
| `m_ReqStep` | `` |
| `m_SubSeq` | `` |
| `m_SubSeqOnError` | `` |
| `m_SubSeqOnReady` | `` |
| `m_Update` | `` |

## Properties

| Name | Type |
| ---- | ---- |
| `p_bStaEntry` | `BOOL` |
| `p_bStaError` | `BOOL` |
| `p_bStaIdle` | `BOOL` |
| `p_bStaReady` | `BOOL` |
| `p_nActStep` | `INT` |
| `p_rstaHistory` | `REFERENCE TO ARRAY[1..10] OF T_MaxString` |
| `p_sActStep` | `T_MaxString` |
| `p_tmStepTime` | `TIME` |
