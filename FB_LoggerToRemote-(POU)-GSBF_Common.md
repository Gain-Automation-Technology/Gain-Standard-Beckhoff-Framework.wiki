[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

# FB_LoggerToRemote (FUNCTION_BLOCK)

Source: [GSBF_Common/POUs/5_Auxiliary/Logging/FB_LoggerToRemote.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/Logging/FB_LoggerToRemote.TcPOU)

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
| `p_nId` | Property | `UDINT` | | Data readed by remote response |
| `p_nIdReaded` | Property | `UDINT` | | Data readed by remote response |
| `p_sCfgSeparationChars` | Property | `STRING(5)` | | Separation chars between variables. Example ', ' |
| [p_stLogData](ST_FB_LoggerToRemote-(DUT)-GSBF_Common) | Property | `ST_FB_LoggerToRemote` | | Data that can be readed by remote |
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
FUNCTION_BLOCK FB_LoggerToRemote EXTENDS FB_Base IMPLEMENTS ITF_FB_LogWriter
VAR
	s_bAddSeperator				: BOOL;		(* used for adding parameters to logstring *)
	s_astBuffer					: ARRAY[0..99] OF ST_FB_LoggerToRemote;
	s_stLogInfo					: ST_FB_LoggerToRemote;
	s_nReadIndex				: UINT;
	s_nWriteIndex				: UINT;
	s_nId						: UDINT := 0;
	
	// Property variables -  You must not read or write these directly, use the property!!!
	s_sSeparationChars			: STRING(5) := ', '; //Select '$t' for tab.
	s_stLogData					: ST_FB_LoggerToRemote;
	s_nIdReaded					: UDINT;
	s_eSeverityLevel			: E_LogSeverity;
END_VAR
```

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_bAddSeperator` | `BOOL` | `` | used for adding parameters to logstring |
| `s_astBuffer` | [ARRAY[0..99] OF ST_FB_LoggerToRemote](ST_FB_LoggerToRemote-%28DUT%29-GSBF_Common) | `` |  |
| `s_stLogInfo` | [ST_FB_LoggerToRemote](ST_FB_LoggerToRemote-%28DUT%29-GSBF_Common) | `` |  |
| `s_nReadIndex` | `UINT` | `` |  |
| `s_nWriteIndex` | `UINT` | `` |  |
| `s_nId` | `UDINT` | `0` |  |
| `s_sSeparationChars` | `STRING(5)` | `', '` | Select '$t' for tab. |
| `s_stLogData` | [ST_FB_LoggerToRemote](ST_FB_LoggerToRemote-%28DUT%29-GSBF_Common) | `` |  |
| `s_nIdReaded` | `UDINT` | `` |  |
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
| `p_nId` | `UDINT` |
| `p_nIdReaded` | `UDINT` |
| `p_sCfgSeparationChars` | `STRING(5)` |
| `p_stLogData` | `ST_FB_LoggerToRemote` |
