[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/Logging/FB_LoggerCore.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/Logging/FB_LoggerCore.TcPOU)

# FB_LoggerCore (FUNCTION_BLOCK)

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
FUNCTION_BLOCK FB_LoggerCore EXTENDS FB_Base IMPLEMENTS ITF_FB_Logger
VAR CONSTANT
	s_nMAXLOGGERS				: UINT := 10;
END_VAR
VAR
	s_aitfLoggers				: ARRAY[0..s_nMAXLOGGERS] OF ITF_FB_LogWriter;
	s_nLoggers					: UINT := 0;

	// Property variables -  You must not read or write these directly, use the property!!!
	s_eSeverityLevel			: E_LogSeverity;
END_VAR
```

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_nMAXLOGGERS` | `UINT` | `10` |  |
| `s_aitfLoggers` | `ARRAY[0..s_nMAXLOGGERS] OF ITF_FB_LogWriter` | `` |  |
| `s_nLoggers` | `UINT` | `0` |  |
| `s_eSeverityLevel` | [E_LogSeverity](E_LogSeverity-%28DUT%29-GBL) | `` | Property variables -  You must not read or write these directly, use the property!!! |

## Methods

| Name | Returns |
| ---- | ------- |
| `m_AddBoolParam` | `` |
| `m_AddIntParam` | `` |
| `m_AddLogger` | `BOOL` |
| `m_AddParam` | `` |
| `m_AddRealParam` | `` |
| `m_AddRealParamRound` | `` |
| `m_AddStringParam` | `` |
| `m_AddUIntParam` | `` |
| `m_AddWordParam` | `` |
| `m_Direct` | `` |
| `m_Finish` | `` |
| `m_FinishDebug` | `` |
| `m_FinishError` | `` |
| `m_FinishFatal` | `` |
| `m_FinishInfo` | `` |
| `m_FinishTrace` | `` |
| `m_FinishWarn` | `` |
| `m_InitLog` | `` |
| `m_Main` | `` |

## Properties

| Name | Type |
| ---- | ---- |
| `p_eSeverityLevel` | `` |
