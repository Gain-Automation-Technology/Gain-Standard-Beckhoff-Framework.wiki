[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

# FB_LoggerToFile (FUNCTION_BLOCK)

Source: [GSBF_Common/POUs/5_Auxiliary/Logging/FB_LoggerToFile.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/Logging/FB_LoggerToFile.TcPOU)

## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
| ---- | ---- | -------- | -------------- | ----------- |
| `FB_Init` | Method | `BOOL` | | FB_Init is always available implicitly and it is used primarily for initialization.
The return value is not evaluated. For a specific influence, you can also declare the
methods explicitly and provide additional code there with the standard initialization
code. You can evaluate the return value. |
| `m_AddParam` | Method | `` | | Method to add parameters to logger.
Takes parameters name and value as input.
Returns TRUE when parameters is added. |
| `m_Finish` | Method | `` | | Method to write the log string containing the header and possible parameters. 
Takes the severity as input.
Returns TRUE if string is written to DB. |
| `m_InitLog` | Method | `` | | Method to add the header to the logger.
Takes as input the instance name, the method name, function name and a description. |
| `m_Main` | Method | `` | | Main method of the FB |
| `p_bCfgAddColumn_Instance` | Property | `BOOL` | | Configuration: Add column to logfile |
| `p_bCfgAddColumn_Position` | Property | `BOOL` | | Configuration: Add column to logfile |
| `p_bCfgAddColumn_PouName` | Property | `BOOL` | | Configuration: Add column to logfile |
| [p_eCfgFileInterval](E_LogToFile_FileInterval-(DUT)-GSBF_Common) | Property | `E_LogToFile_FileInterval` | | Interval on which a new file is created |
| [p_eSeverityLevel](E_LogSeverity-(DUT)-GSBF_Common) | Property | `E_LogSeverity` | | minimum Severity level to log |
| `p_nCfgFileLifeTime` | Property | `UDINT` | | File life time in days, when a file lifes after the file-life-time then it is deleted. 0 = Do not delete files |
| `p_nCfgMaxBufferFlushIntervalMs` | Property | `UINT` | | Maximum time data stays in buffers in ms |
| `p_nIsErrorCode` | Property | `UDINT` | | Errorcode write command |
| `p_rasCfgHeaderParamNames` | Property | `REFERENCE TO ARRAY[1..20] OF T_MaxString` | | Name of the parameter header names. Example 'Parameter1' |
| `p_sCfgDirectory` | Property | `T_MaxString` | | Name of the directory. Example 'C:\Log\' |
| `p_sCfgFileExtension` | Property | `STRING(3)` | | File name extension Example 'csv' |
| `p_sCfgFileName` | Property | `T_MaxString` | | Set the file name without extension and path |
| `p_sCfgSeparationChars` | Property | `STRING(5)` | | Separation chars between variables. Example ', ' |
| `p_sInstancePath` | Property | `T_MaxString` | FB_Base |  |

## Description

The FunctionBlock FB_LoggerToFile is used to log messages/segments to files.
The FB takes the filename, file extension, directory, the header, separation characters and the max buffer interval as input.
As output this FB gives back the error code.
This FB gives the possibility to create a string containing: instance name, method name, multiple parameters with values etc.
This string can then be written to a file.

## Declaration

```st
(* The FunctionBlock FB_LoggerToFile is used to log messages/segments to files.
The FB takes the filename, file extension, directory, the header, separation characters and the max buffer interval as input.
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
	s_sCfgSeparationChars		: STRING(5) := ', '; //Select '$t' for tab.
	s_nCfgMaxBufferFlushIntervalMs	: UINT := 1000; //[ms] Maximum interval after which buffer is flushed to file.
	s_nIsErrorCode				: UDINT;
	s_nCfgFileLifeTime			: UDINT; //Life time files in days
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
| `s_sCfgSeparationChars` | `STRING(5)` | `', '` | Select '$t' for tab. |
| `s_nCfgMaxBufferFlushIntervalMs` | `UINT` | `1000` | [ms] Maximum interval after which buffer is flushed to file. |
| `s_nIsErrorCode` | `UDINT` | `` |  |
| `s_nCfgFileLifeTime` | `UDINT` | `` | Life time files in days |
| `s_eFileInterval` | [E_LogToFile_FileInterval](E_LogToFile_FileInterval-%28DUT%29-GSBF_Common) | `` |  |
| `s_eSeverityLevel` | [E_LogSeverity](E_LogSeverity-%28DUT%29-GSBF_Common) | `` |  |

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
| `p_bCfgAddColumn_Instance` | `BOOL` |
| `p_bCfgAddColumn_Position` | `BOOL` |
| `p_bCfgAddColumn_PouName` | `BOOL` |
| `p_eCfgFileInterval` | `E_LogToFile_FileInterval` |
| `p_eSeverityLevel` | `E_LogSeverity` |
| `p_nCfgFileLifeTime` | `UDINT` |
| `p_nCfgMaxBufferFlushIntervalMs` | `UINT` |
| `p_nIsErrorCode` | `UDINT` |
| `p_rasCfgHeaderParamNames` | `REFERENCE TO ARRAY[1..20] OF T_MaxString` |
| `p_sCfgDirectory` | `T_MaxString` |
| `p_sCfgFileExtension` | `STRING(3)` |
| `p_sCfgFileName` | `T_MaxString` |
| `p_sCfgSeparationChars` | `STRING(5)` |
