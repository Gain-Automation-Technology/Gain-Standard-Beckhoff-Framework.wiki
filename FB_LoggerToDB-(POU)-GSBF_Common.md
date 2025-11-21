[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

# FB_LoggerToDB (FUNCTION_BLOCK)

Source: [GSBF_Common/POUs/5_Auxiliary/Logging/FB_LoggerToDB.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/Logging/FB_LoggerToDB.TcPOU)

## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
| ---- | ---- | -------- | -------------- | ----------- |
| `m_AddParam` | Method | `` | | Method to add parameters to logger.
Takes parameters name and value as input.
Returns TRUE when parameters is added. |
| `m_Finish` | Method | `` | | Method to write the log string containing the header and possible parameters. 
Takes the severity as input.
Returns TRUE if string is written to DB. |
| `m_InitLog` | Method | `` | | Method to add the header to the logger.
Takes as input the instance name, the method name, function name and a description. |
| `m_Main` | Method | `` | | Main method of the FB |
| [p_eSeverityLevel](E_LogSeverity-(DUT)-GSBF_Common) | Property | `E_LogSeverity` | | minimum Severity level to log |
| `p_nCfgMaxBufferFlushIntervalMs` | Property | `UINT` | | Maximum time data stays in buffers in ms |
| `p_sCfgSeparationChars` | Property | `STRING(5)` | | Separation chars between variables. Example ', ' |
| `p_sInstancePath` | Property | `T_MaxString` | FB_Base |  |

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
FUNCTION_BLOCK FB_LoggerToDB EXTENDS FB_Base IMPLEMENTS ITF_FB_LogWriter
VAR
	s_bAddSeperator				: BOOL;		(* used for adding parameters to logstring *)
	
	///Date and time related variables
	s_nCycleCnt					: UDINT;
	s_tonTimeOutHandShake		: TON;
	
	///Texts and pointers
	s_nBufferPointer			: DWORD := 0;
	s_bBufferA					: BOOL := TRUE;
	s_sLogString				: STRING(999);	(* filled by methods m_Add<type>Param *)
	
	//Info to Dataservice
	s_anToHmiWriteBufferA			: ARRAY[0..20000] OF BYTE;
	s_anToHmiWriteBufferB			: ARRAY[0..20000] OF BYTE;
	s_nToHmiBufferToWrite			: INT;	// 0 = Idle, 1 = A, 2=B
	s_nToHmiWriteSize				: DWORD;
	s_nFromHmiBufferWriteDone		: INT;	// 0 => Idle, 1 => A done, 2 => B Done

	// Property variables -  You must not read or write these directly, use the property!!!
	s_sSeparationChars			: STRING(5) := ', '; //Select '$t' for tab.
	s_nMaxBufferFlushIntervalMs: UINT := 1000; //[ms] Maximum interval after which buffer is flushed to file.
	s_eSeverityLevel			: E_LogSeverity;

END_VAR
```

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_bAddSeperator` | `BOOL` | `` | used for adding parameters to logstring |
| `s_nCycleCnt` | `UDINT` | `` | /Date and time related variables |
| `s_tonTimeOutHandShake` | `TON` | `` |  |
| `s_nBufferPointer` | `DWORD` | `0` | /Texts and pointers |
| `s_bBufferA` | `BOOL` | `TRUE` |  |
| `s_sLogString` | `STRING(999)` | `` | filled by methods m_Add<type>Param |
| `s_anToHmiWriteBufferA` | `ARRAY[0..20000] OF BYTE` | `` | Info to Dataservice |
| `s_anToHmiWriteBufferB` | `ARRAY[0..20000] OF BYTE` | `` |  |
| `s_nToHmiBufferToWrite` | `INT` | `` | 0 = Idle, 1 = A, 2=B |
| `s_nToHmiWriteSize` | `DWORD` | `` |  |
| `s_nFromHmiBufferWriteDone` | `INT` | `` | 0 => Idle, 1 => A done, 2 => B Done |
| `s_sSeparationChars` | `STRING(5)` | `', '` | Select '$t' for tab. |
| `s_nMaxBufferFlushIntervalMs` | `UINT` | `1000` | [ms] Maximum interval after which buffer is flushed to file. |
| `s_eSeverityLevel` | [E_LogSeverity](E_LogSeverity-%28DUT%29-GSBF_Common) | `` |  |

## Methods

| Name | Returns |
| ---- | ------- |
| `m_AddParam` | `` |
| `m_Finish` | `` |
| `m_InitLog` | `` |
| `m_Main` | `` |

## Properties

| Name | Type |
| ---- | ---- |
| `p_eSeverityLevel` | `E_LogSeverity` |
| `p_nCfgMaxBufferFlushIntervalMs` | `UINT` |
| `p_sCfgSeparationChars` | `STRING(5)` |
