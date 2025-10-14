[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/Logging/FB_GBL_Logger.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/Logging/FB_GBL_Logger.TcPOU)

# FB_GBL_Logger (FUNCTION_BLOCK)

## Description

The FunctionBlock FB_GBL_Logger is used to log messages/segments to Databases, files or the systems output.
The FB takes the type the messages/segments has to be logged to, the severity level, filename, 
file extension, directory, seperation characters and the max buffer interval as input.
As output this FB gives back the error code.
This FB gives the possibility to create a string containing: instance name, method name, multiple parameters with values etc.
This string can then be written to a DB, file or the systems output.

## Declaration

```st
(* The FunctionBlock FB_GBL_Logger is used to log messages/segments to Databases, files or the systems output.
The FB takes the type the messages/segments has to be logged to, the severity level, filename, 
file extension, directory, seperation characters and the max buffer interval as input.
As output this FB gives back the error code.
This FB gives the possibility to create a string containing: instance name, method name, multiple parameters with values etc.
This string can then be written to a DB, file or the systems output.*)
FUNCTION_BLOCK FB_GBL_Logger EXTENDS FB_Base
VAR_INPUT
	i_eType						: E_LogType := E_LogType.Output;
	i_eLogSeverityLevel			: E_LogSeverity := E_LogSeverity.Error;
	i_sFileName					: STRING(254);
	i_sFileExtension			: STRING(3);
	i_sDirectory				: STRING(254);
	i_sSeperationChars			: STRING(5) := ', '; 	//Select '$t' for tab.
	i_nMaxBufferFlushIntervalMs	: UINT := 60000; 		//[ms] Maximum interval after which time buffer is flushed to file.
END_VAR
VAR_OUTPUT
	q_nErrorCode_FileLogger 	: UDINT;
	q_nErrorCode_DBLogger 		: UDINT;
	q_nErrorCode_OutputLogger 	: UDINT;
END_VAR
VAR
	s_fbFileLogger		: FB_LoggerToFile;
	s_fbDBLogger		: FB_LoggerToDB;
	s_fbOutputLogger	: FB_LoggerToOutput;
END_VAR
```

## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_eType` | `E_LogType` | `E_LogType.Output` |  |
| `i_eLogSeverityLevel` | [E_LogSeverity](E_LogSeverity-%28DUT%29-GBL) | `E_LogSeverity.Error` |  |
| `i_sFileName` | `STRING(254)` | `` |  |
| `i_sFileExtension` | `STRING(3)` | `` |  |
| `i_sDirectory` | `STRING(254)` | `` |  |
| `i_sSeperationChars` | `STRING(5)` | `', '` | Select '$t' for tab. |
| `i_nMaxBufferFlushIntervalMs` | `UINT` | `60000` | [ms] Maximum interval after which time buffer is flushed to file. |

## Outputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `q_nErrorCode_FileLogger` | `UDINT` | `` |  |
| `q_nErrorCode_DBLogger` | `UDINT` | `` |  |
| `q_nErrorCode_OutputLogger` | `UDINT` | `` |  |

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_fbFileLogger` | `FB_LoggerToFile` | `` |  |
| `s_fbDBLogger` | `FB_LoggerToDB` | `` |  |
| `s_fbOutputLogger` | `FB_LoggerToOutput` | `` |  |

## Methods

| Name | Returns |
| ---- | ------- |
| `m_AddBoolParam` | `` |
| `m_AddIntParam` | `` |
| `m_AddRealParam` | `` |
| `m_AddStringParam` | `` |
| `m_AddWordParam` | `` |
| `m_InitLogString` | `` |
| `m_LogDirect` | `` |
| `m_Main` | `` |
| `m_WriteLogString` | `` |
