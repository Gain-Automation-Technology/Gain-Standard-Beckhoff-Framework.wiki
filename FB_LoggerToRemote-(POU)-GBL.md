[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/Logging/FB_LoggerToRemote.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/Logging/FB_LoggerToRemote.TcPOU)

# FB_LoggerToRemote (FUNCTION_BLOCK)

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
	s_sSeperationChars			: STRING(5) := ', '; //Select '$t' for tab.
	s_stLogData					: ST_FB_LoggerToRemote;
	s_nIdReaded					: UDINT;
	s_eSeverityLevel			: E_LogSeverity;
END_VAR
```

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_bAddSeperator` | `BOOL` | `` | used for adding parameters to logstring |
| `s_astBuffer` | `ARRAY[0..99] OF ST_FB_LoggerToRemote` | `` |  |
| `s_stLogInfo` | [ST_FB_LoggerToRemote](ST_FB_LoggerToRemote-%28DUT%29-GBL) | `` |  |
| `s_nReadIndex` | `UINT` | `` |  |
| `s_nWriteIndex` | `UINT` | `` |  |
| `s_nId` | `UDINT` | `0` |  |
| `s_sSeperationChars` | `STRING(5)` | `', '` | Select '$t' for tab. |
| `s_stLogData` | [ST_FB_LoggerToRemote](ST_FB_LoggerToRemote-%28DUT%29-GBL) | `` |  |
| `s_nIdReaded` | `UDINT` | `` |  |
| `s_eSeverityLevel` | [E_LogSeverity](E_LogSeverity-%28DUT%29-GBL) | `` |  |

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
| `p_eSeverityLevel` | `` |
| `p_nId` | `` |
| `p_nIdReaded` | `` |
| `p_sCfgSeperationChars` | `` |
| `p_stLogData` | `` |
