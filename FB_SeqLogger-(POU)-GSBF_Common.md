[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

# FB_SeqLogger (FUNCTION_BLOCK)

Source: [GSBF_Common/POUs/5_Auxiliary/Sequence/FB_SeqLogger.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/Sequence/FB_SeqLogger.TcPOU)

## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
| ---- | ---- | -------- | -------------- | ----------- |
| `i_nSeq` | Input | `INT` | | Current Sequencer state |
| `i_sTextSeqName` | Input | `STRING(50)` | | text with Sequencer name to be printed within the message |
| `i_sTextSeqStep` | Input | `STRING(100)` | | text with Sequencer step name to be printen within the message |
| `q_bEntry` | Output | `BOOL` | | 1st time step active (Entry) |
| `m_Main` | Method | `` | | Main method implementation |
| `p_sInstancePath` | Property | `T_MaxString` | FB_Base |  |

## Description

/  Funtion to be called to print a message as an event of Windows
/  Only prints a message when sequencer is changing it's case

## Declaration

```st
///  Funtion to be called to print a message as an event of Windows					 
///  Only prints a message when sequencer is changing it's case 						 
FUNCTION_BLOCK FB_SeqLogger EXTENDS FB_Base
VAR_INPUT
	i_nSeq: INT;						// Current Sequencer state 
	i_sTextSeqName: STRING(50);			// text with Sequencer name to be printed within the message 
	i_sTextSeqStep: STRING(100);		// text with Sequencer step name to be printen within the message
END_VAR
VAR_OUTPUT
	q_bEntry: BOOL;						// 1st time step active (Entry) 
END_VAR
VAR
	s_sTextTmp1: STRING;
	s_sTextTmp2: STRING(255);
	s_nOldSeq: INT := -1;
END_VAR
```

## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_nSeq` | `INT` | `` | Current Sequencer state |
| `i_sTextSeqName` | `STRING(50)` | `` | text with Sequencer name to be printed within the message |
| `i_sTextSeqStep` | `STRING(100)` | `` | text with Sequencer step name to be printen within the message |

## Outputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `q_bEntry` | `BOOL` | `` | 1st time step active (Entry) |

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_sTextTmp1` | `STRING` | `` |  |
| `s_sTextTmp2` | `STRING(255)` | `` |  |
| `s_nOldSeq` | `INT` | `-1` |  |

## Methods

| Name | Returns |
| ---- | ------- |
| `m_Main` | `` |
