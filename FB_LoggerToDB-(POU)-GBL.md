[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/Logging/FB_LoggerToDB.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/Logging/FB_LoggerToDB.TcPOU)

# FB_LoggerToDB (FUNCTION_BLOCK)

## Description

The FunctionBlock FB_LoggerToDB is used to log messages/segments to Databases.
The FB takes the max buffer interval after which the buffer is flusehd to file as input.
This FB gives the possibility to create a string containing: instance name, method name, multiple parameters with values etc.
This string can then be written to a DB.

## Declaration

```st
(* The FunctionBlock FB_LoggerToDB is used to log messages/segments to Databases.
The FB takes the max buffer interval after which the buffer is flusehd to file as input.
This FB gives the possibility to create a string containing: instance name, method name, multiple parameters with values etc.
This string can then be written to a DB.*)
FUNCTION_BLOCK FB_LoggerToDB EXTENDS FB_Base
VAR_INPUT
	i_nMaxBufferFlushIntervalMs	: UINT := 60000; //[ms] Maximum interval after which buffer is flushed to file.
	i_sSeperationChars			: STRING(5) := ': '; //Select '$t' for tab.
END_VAR
VAR
	s_bFirstParam				: BOOL;		(* used for adding parameters to logstring *)
	
	///Date and time related variables
	s_nCycleCnt					: UDINT;
	s_tonTimeOutHandShake		: TON;
	
	///Texts and pointers
	s_nBufferPointer			: DWORD;
	s_bBufferA					: BOOL;
	s_sLogString				: STRING(500);	(* filled by methods m_Add<type>Param *)
	s_sSeperationChars			: STRING(1) := '$09';	//TAB
	
	//Info to Dataservice
	s_anToHmiWriteBufferA			: ARRAY[0..20000] OF BYTE;
	s_anToHmiWriteBufferB			: ARRAY[0..20000] OF BYTE;
	s_nToHmiBufferToWrite			: INT;	// 0 = Idle, 1 = A, 2=B
	s_nToHmiWriteSize				: DWORD;
	s_nFromHmiBufferWriteDone		: INT;	// 0 => Idle, 1 => A done, 2 => B Done
END_VAR
```

## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_nMaxBufferFlushIntervalMs` | `UINT` | `60000` | [ms] Maximum interval after which buffer is flushed to file. |
| `i_sSeperationChars` | `STRING(5)` | `': '` | Select '$t' for tab. |

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_bFirstParam` | `BOOL` | `` | used for adding parameters to logstring |
| `s_nCycleCnt` | `UDINT` | `` | /Date and time related variables |
| `s_tonTimeOutHandShake` | `TON` | `` |  |
| `s_nBufferPointer` | `DWORD` | `` | /Texts and pointers |
| `s_bBufferA` | `BOOL` | `` |  |
| `s_sLogString` | `STRING(500)` | `` | filled by methods m_Add<type>Param |
| `s_sSeperationChars` | `STRING(1)` | `'$09'` | TAB |
| `s_anToHmiWriteBufferA` | `ARRAY[0..20000] OF BYTE` | `` | Info to Dataservice |
| `s_anToHmiWriteBufferB` | `ARRAY[0..20000] OF BYTE` | `` |  |
| `s_nToHmiBufferToWrite` | `INT` | `` | 0 = Idle, 1 = A, 2=B |
| `s_nToHmiWriteSize` | `DWORD` | `` |  |
| `s_nFromHmiBufferWriteDone` | `INT` | `` | 0 => Idle, 1 => A done, 2 => B Done |

## Methods

| Name | Returns |
| ---- | ------- |
| `_m_AddParam` | `` |
| `FB_init` | `BOOL` |
| `m_AddBoolParam` | `` |
| `m_AddIntParam` | `` |
| `m_AddRealParam` | `` |
| `m_AddRealParamRound` | `` |
| `m_AddStringParam` | `` |
| `m_AddUIntParam` | `` |
| `m_AddWordParam` | `` |
| `m_InitLogString` | `` |
| `m_LogDirect` | `` |
| `m_Main` | `` |
| `m_WriteStringToDB` | `` |
