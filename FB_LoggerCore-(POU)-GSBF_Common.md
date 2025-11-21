[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

# FB_LoggerCore (FUNCTION_BLOCK)

Source: [GSBF_Common/POUs/5_Auxiliary/Logging/FB_LoggerCore.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/Logging/FB_LoggerCore.TcPOU)

## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
| ---- | ---- | -------- | -------------- | ----------- |
| `m_AddBoolParam` | Method | `` | | Method to add BOOL parameter to logger.
Takes parameter name and value as input. |
| `m_AddIntParam` | Method | `` | | Method to add INT parameter to logger.
Takes parameter name and value as input. |
| `m_AddLogger` | Method | `BOOL` | | Add logger |
| `m_AddParam` | Method | `` | | Method to add parameters to logger.
Takes parameters name and value as input.
Returns TRUE when parameters is added. |
| `m_AddRealParam` | Method | `` | | Method to add REAL parameter to logger.
Takes parameter name and value as input. |
| `m_AddRealParamRound` | Method | `` | | Method to add rounded REAL parameter to logger.
Takes parameter name, parameters value and number of decimals parameter has to be rounded to as input. |
| `m_AddStringParam` | Method | `` | | Method to add STRING parameter to logger.
Takes parameter name and value as input. |
| `m_AddUIntParam` | Method | `` | | Method to add UINT parameter to logger.
Takes parameter name and value as input. |
| `m_AddWordParam` | Method | `` | | Method to add WORD parameter to logger.
Takes parameter name and value as input. |
| `m_Direct` | Method | `` | | Method that logs the message directly, it only writes the header of the logger without parameters.
As input it takes the severity of the message, the instance name, the method name, function name and a description. |
| `m_Finish` | Method | `` | | Method to write the log string containing the header and possible parameters. 
Takes the severity as input. |
| `m_FinishDebug` | Method | `` | | Method to write the log string containing the header and possible parameters. |
| `m_FinishError` | Method | `` | | Method to write the log string containing the header and possible parameters. |
| `m_FinishFatal` | Method | `` | | Method to write the log string containing the header and possible parameters. |
| `m_FinishInfo` | Method | `` | | Method to write the log string containing the header and possible parameters. |
| `m_FinishTrace` | Method | `` | | Method to write the log string containing the header and possible parameters. |
| `m_FinishWarn` | Method | `` | | Method to write the log string containing the header and possible parameters. |
| `m_InitLog` | Method | `` | | Method to add the header to the logger.
Takes as input the instance name, the method name, function name and a description. |
| `m_Main` | Method | `` | | Main method of the FB. |
| [p_eSeverityLevel](E_LogSeverity-(DUT)-GSBF_Common) | Property | `E_LogSeverity` | | minimum Severity level to log |
| `p_sInstancePath` | Property | `T_MaxString` | FB_Base |  |

## Description

The FunctionBlock FB_Logger is used to log messages/segments to Databases, files or the systems output.
The FB takes the type the messages/segments has to be logged to, the severity level, filename, 
file extension, directory, separation characters and the max buffer interval as input.
As output this FB gives back the error code.
This FB gives the possibility to create a string containing: instance name, method name, multiple parameters with values etc.
This string can then be written to a DB, file or the systems output.

## Declaration

```st
(* The FunctionBlock FB_Logger is used to log messages/segments to Databases, files or the systems output.
The FB takes the type the messages/segments has to be logged to, the severity level, filename, 
file extension, directory, separation characters and the max buffer interval as input.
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
| `s_aitfLoggers` | [ARRAY[0..s_nMAXLOGGERS] OF ITF_FB_LogWriter](ITF_FB_LogWriter-%28ITF%29-GSBF_Common) | `` |  |
| `s_nLoggers` | `UINT` | `0` |  |
| `s_eSeverityLevel` | [E_LogSeverity](E_LogSeverity-%28DUT%29-GSBF_Common) | `` | Property variables -  You must not read or write these directly, use the property!!! |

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
| `p_eSeverityLevel` | `E_LogSeverity` |
