[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/Logging/FB_LoggerToFile.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/Logging/FB_LoggerToFile.TcPOU)

# FB_LoggerToFile (FUNCTION_BLOCK)

## Description

The FunctionBlock FB_LoggerToFile is used to log messages/segments to files.
The FB takes the filename, file extension, directory, the header, seperation characters and the max buffer interval as input.
As output this FB gives back the error code.
This FB gives the possibility to create a string containing: instance name, method name, multiple parameters with values etc.
This string can then be written to a file.

## Declaration

```st
(* The FunctionBlock FB_LoggerToFile is used to log messages/segments to files.
The FB takes the filename, file extension, directory, the header, seperation characters and the max buffer interval as input.
As output this FB gives back the error code.
This FB gives the possibility to create a string containing: instance name, method name, multiple parameters with values etc.
This string can then be written to a file.*)
FUNCTION_BLOCK FB_LoggerToFile EXTENDS FB_Base
VAR_INPUT
	i_sFileName					: STRING(254);
	i_sFileExtension			: STRING(3);
	i_sDirectory				: STRING(254);
	i_sHeader					: STRING(254);
	i_sSeperationChars			: STRING(5) := ', '; //Select '$t' for tab.
	i_nMaxBufferFlushIntervalMs	: UINT := 60000; //[ms] Maximum interval after which buffer is flushed to file.
END_VAR
VAR_OUTPUT
	q_nErrorCode				: UDINT;						// Error code 
END_VAR
VAR
	s_bBufferA					: BOOL;
	s_bFirstParam				: BOOL;		(* used for adding parameters to logstring *)
	s_sLogString				: STRING(1000);	(* filled by methods m_Add<type>Param *)
	s_nBufferPointer			: DWORD;
	s_anWriteBufferA			: ARRAY[0..20000] OF BYTE;
	s_anWriteBufferB			: ARRAY[0..20000] OF BYTE;
	//Day and time
	s_nDayOfWeek				: WORD;
	s_nDayOfMonth				: WORD;
	s_nLastDayOfWeek			: WORD;
	s_nLastDayOfMonth			: WORD;
	s_sTimeString				: STRING(30);
	s_sHeader					: STRING(254);
	s_sFullPathAndFileName		: STRING(254);	(* Path & filename from file to open *)
END_VAR
```

## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_sFileName` | `STRING(254)` | `` |  |
| `i_sFileExtension` | `STRING(3)` | `` |  |
| `i_sDirectory` | `STRING(254)` | `` |  |
| `i_sHeader` | `STRING(254)` | `` |  |
| `i_sSeperationChars` | `STRING(5)` | `', '` | Select '$t' for tab. |
| `i_nMaxBufferFlushIntervalMs` | `UINT` | `60000` | [ms] Maximum interval after which buffer is flushed to file. |

## Outputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `q_nErrorCode` | `UDINT` | `` | Error code |

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_bBufferA` | `BOOL` | `` |  |
| `s_bFirstParam` | `BOOL` | `` | used for adding parameters to logstring |
| `s_sLogString` | `STRING(1000)` | `` | filled by methods m_Add<type>Param |
| `s_nBufferPointer` | `DWORD` | `` |  |
| `s_anWriteBufferA` | `ARRAY[0..20000] OF BYTE` | `` |  |
| `s_anWriteBufferB` | `ARRAY[0..20000] OF BYTE` | `` |  |
| `s_nDayOfWeek` | `WORD` | `` | Day and time |
| `s_nDayOfMonth` | `WORD` | `` |  |
| `s_nLastDayOfWeek` | `WORD` | `` |  |
| `s_nLastDayOfMonth` | `WORD` | `` |  |
| `s_sTimeString` | `STRING(30)` | `` |  |
| `s_sHeader` | `STRING(254)` | `` |  |
| `s_sFullPathAndFileName` | `STRING(254)` | `` | Path & filename from file to open |

## Methods

| Name | Returns |
| ---- | ------- |
| `_m_AddParam` | `` |
| `_m_BufferToFile` | `BOOL` |
| `m_AddBoolParam` | `` |
| `m_AddIntParam` | `` |
| `m_AddRealParam` | `` |
| `m_AddRealParamRound` | `` |
| `m_AddStringParam` | `` |
| `m_AddUIntParam` | `` |
| `m_AddWordParam` | `` |
| `m_InitEmptyLogString` | `` |
| `m_InitLogString` | `` |
| `m_LogDirect` | `` |
| `m_Main` | `` |
| `m_WriteStringToLog` | `` |
