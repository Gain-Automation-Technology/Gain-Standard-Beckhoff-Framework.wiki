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
FUNCTION_BLOCK FB_LoggerToFile EXTENDS FB_Base IMPLEMENTS ITF_FB_LogWriter
VAR
	s_bBufferA					: BOOL;
	s_sLogString				: STRING(999);	(* filled by methods m_Add<type>Param *)
	s_nBufferPointer			: DWORD;
	s_anWriteBufferA			: ARRAY[0..20000] OF BYTE;
	s_anWriteBufferB			: ARRAY[0..20000] OF BYTE;
	//Day and time
	s_sActFileNameDate			: STRING[10];
	s_sPrevFileNameDate			: STRING[10];
	s_sFullPathAndFileName		: T_MaxString;	(* Path & filename from file to open *)
	s_sHeader					: STRING(2000);
	s_asHeaderParamNames		: ARRAY[1..20] OF T_MaxString;
	
	s_sFileName_Full			: T_MaxString;
	
	s_bCmdCheckForOldFiles		: BOOL;
	
	s_nIndex					: UINT;

	s_fbGetLocalTime			: NT_GetTime;
	s_stLocalTimeStruct			: TIMESTRUCT;

// Property variables -  You must not read or write these directly, use the property!!!
	s_bCfgAddColumn_Instance	: BOOL := TRUE;
	s_bCfgAddColumn_Position	: BOOL := TRUE;
	s_bCfgAddColumn_PouName		: BOOL := TRUE;
	s_bCfgAddColumn_Description	: BOOL := TRUE;
	s_sCfgFileName				: T_MaxString;
	s_sCfgFileExtension			: STRING(3);
	s_sCfgDirectory				: T_MaxString;
	s_sCfgSeperationChars		: STRING(5) := ', '; //Select '$t' for tab.
	s_nCfgMaxBufferFlushIntervalMs	: UINT := 1000; //[ms] Maximum interval after which buffer is flushed to file.
	s_nIsErrorCode				: UDINT;
	s_nCfgFileLifeTime			: UDINT;
	s_eFileInterval				: E_LogToFile_FileInterval;
	s_eSeverityLevel			: E_LogSeverity;
	
END_VAR
```

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_bBufferA` | `BOOL` | `` |  |
| `s_sLogString` | `STRING(999)` | `` | filled by methods m_Add<type>Param |
| `s_nBufferPointer` | `DWORD` | `` |  |
| `s_anWriteBufferA` | `ARRAY[0..20000] OF BYTE` | `` |  |
| `s_anWriteBufferB` | `ARRAY[0..20000] OF BYTE` | `` |  |
| `s_sActFileNameDate` | `STRING[10]` | `` | Day and time |
| `s_sPrevFileNameDate` | `STRING[10]` | `` |  |
| `s_sFullPathAndFileName` | `T_MaxString` | `` | Path & filename from file to open |
| `s_sHeader` | `STRING(2000)` | `` |  |
| `s_asHeaderParamNames` | `ARRAY[1..20] OF T_MaxString` | `` |  |
| `s_sFileName_Full` | `T_MaxString` | `` |  |
| `s_bCmdCheckForOldFiles` | `BOOL` | `` |  |
| `s_nIndex` | `UINT` | `` |  |
| `s_fbGetLocalTime` | `NT_GetTime` | `` |  |
| `s_stLocalTimeStruct` | `TIMESTRUCT` | `` |  |
| `s_bCfgAddColumn_Instance` | `BOOL` | `TRUE` | Property variables -  You must not read or write these directly, use the property!!! |
| `s_bCfgAddColumn_Position` | `BOOL` | `TRUE` |  |
| `s_bCfgAddColumn_PouName` | `BOOL` | `TRUE` |  |
| `s_bCfgAddColumn_Description` | `BOOL` | `TRUE` |  |
| `s_sCfgFileName` | `T_MaxString` | `` |  |
| `s_sCfgFileExtension` | `STRING(3)` | `` |  |
| `s_sCfgDirectory` | `T_MaxString` | `` |  |
| `s_sCfgSeperationChars` | `STRING(5)` | `', '` | Select '$t' for tab. |
| `s_nCfgMaxBufferFlushIntervalMs` | `UINT` | `1000` | [ms] Maximum interval after which buffer is flushed to file. |
| `s_nIsErrorCode` | `UDINT` | `` |  |
| `s_nCfgFileLifeTime` | `UDINT` | `` |  |
| `s_eFileInterval` | [E_LogToFile_FileInterval](E_LogToFile_FileInterval-%28DUT%29-GBL) | `` |  |
| `s_eSeverityLevel` | [E_LogSeverity](E_LogSeverity-%28DUT%29-GBL) | `` |  |

## Methods

| Name | Returns |
| ---- | ------- |
| `_m_BufferToFile` | `BOOL` |
| `_m_DeleteFiles` | `BOOL` |
| `FB_Init` | `BOOL` |
| `m_AddParam` | `` |
| `m_Finish` | `` |
| `m_InitLog` | `` |
| `m_Main` | `` |

## Properties

| Name | Type |
| ---- | ---- |
| `p_bCfgAddColumn_Instance` | `Add column to logfile *)` |
| `p_bCfgAddColumn_Position` | `Add column to logfile *)` |
| `p_bCfgAddColumn_PouName` | `Add column to logfile *)` |
| `p_eCfgFileInterval` | `` |
| `p_eSeverityLevel` | `` |
| `p_nCfgFileLifeTime` | `` |
| `p_nCfgMaxBufferFlushIntervalMs` | `` |
| `p_nIsErrorCode` | `` |
| `p_rasCfgHeaderParamNames` | `` |
| `p_sCfgDirectory` | `\Log\' *)` |
| `p_sCfgFileExtension` | `` |
| `p_sCfgFileName` | `` |
| `p_sCfgSeperationChars` | `` |
