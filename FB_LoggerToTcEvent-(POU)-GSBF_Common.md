[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

# FB_LoggerToTcEvent (FUNCTION_BLOCK)

Source: [GSBF_Common/POUs/5_Auxiliary/Logging/FB_LoggerToTcEvent.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/Logging/FB_LoggerToTcEvent.TcPOU)

## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
| ---- | ---- | -------- | -------------- | ----------- |
| `m_AddParam` | Method | `` | | Method to add parameters to logger.
Takes parameters name and value as input.
Returns TRUE when parameters is added. |
| `m_Finish` | Method | `` | | Method to write the log string containing the header and possible parameters. 
Takes the severity as input.
Returns TRUE if string is written to systems output. |
| `m_InitLog` | Method | `` | | Method to add the header to the logger.
Takes as input the instance name, the method name, function name and a description. |
| `m_Main` | Method | `` | | Main method of the FB |
| [p_eSeverityLevel](E_LogSeverity-(DUT)-GSBF_Common) | Property | `E_LogSeverity` | | minimum Severity level to log |
| `p_sCfgSeparationChars` | Property | `STRING(5)` | | Separation chars between variables. Example ', ' |
| `p_stDebugEventEntry` | Property | `TcEventEntry` | | Set Debug event entry |
| `p_stErrorEventEntry` | Property | `TcEventEntry` | | Set Error event entry |
| `p_stFatalEventEntry` | Property | `TcEventEntry` | | Set Fatal event entry |
| `p_stInfoEventEntry` | Property | `TcEventEntry` | | Set Info event entry |
| `p_stTraceEventEntry` | Property | `TcEventEntry` | | Set Trace event entry |
| `p_stWarningEventEntry` | Property | `TcEventEntry` | | Set Warning event entry |
| `p_sInstancePath` | Property | `T_MaxString` | FB_Base |  |

## Description

The FunctionBlock FB_LoggerToOutput is used to log messages/segments to the systems output.
The FB takes the separation characters as input.
This FB gives the possibility to create a string containing: instance name, method name, multiple parameters with values etc.
This string can then be written to the systems output.

## Declaration

```st
(* The FunctionBlock FB_LoggerToOutput is used to log messages/segments to the systems output.
The FB takes the separation characters as input.
This FB gives the possibility to create a string containing: instance name, method name, multiple parameters with values etc.
This string can then be written to the systems output.*)
FUNCTION_BLOCK FB_LoggerToTcEvent EXTENDS FB_Base IMPLEMENTS ITF_FB_LogWriter
VAR
	s_sLogString: STRING(500);
	s_sPosition		: T_MaxString;
	s_sPouName		: T_MaxString;
	s_sInstance		: T_MaxString;
	s_bAddSeperator	: BOOL;

// Property variables -  You must not read or write these directly, use the property!!!
	s_sSeparationChars			: STRING(5) := ', '; //Select '$t' for tab.
	s_eSeverityLevel			: E_LogSeverity;
	
    s_fbMsgFatal  					: FB_TcMessage;	
	s_fbMsgError  					: FB_TcMessage;		
	s_fbMsgWarn	  					: FB_TcMessage;	
	s_fbMsgInfo   					: FB_TcMessage;		
	s_fbMsgDebug   					: FB_TcMessage;	
	s_fbMsgTrace  					: FB_TcMessage;		
	
	s_stFatalEventEntry 			: TcEventEntry := TC_EVENTS.GSBF_TcLogger.Event_Fatal;
	s_stErrorEventEntry 			: TcEventEntry := TC_EVENTS.GSBF_TcLogger.Event_Error;
	s_stWarningEventEntry 			: TcEventEntry := TC_EVENTS.GSBF_TcLogger.Event_Warning;
	s_stInfoEventEntry 				: TcEventEntry := TC_EVENTS.GSBF_TcLogger.Event_Info;
	s_stDebugEventEntry 			: TcEventEntry := TC_EVENTS.GSBF_TcLogger.Event_Debug;
	s_stTraceEventEntry 			: TcEventEntry := TC_EVENTS.GSBF_TcLogger.Event_Trace;	
END_VAR
```

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_sLogString` | `STRING(500)` | `` |  |
| `s_sPosition` | `T_MaxString` | `` |  |
| `s_sPouName` | `T_MaxString` | `` |  |
| `s_sInstance` | `T_MaxString` | `` |  |
| `s_bAddSeperator` | `BOOL` | `` |  |
| `s_sSeparationChars` | `STRING(5)` | `', '` | Select '$t' for tab. |
| `s_eSeverityLevel` | [E_LogSeverity](E_LogSeverity-%28DUT%29-GSBF_Common) | `` |  |
| `s_fbMsgFatal` | `FB_TcMessage` | `` |  |
| `s_fbMsgError` | `FB_TcMessage` | `` |  |
| `s_fbMsgWarn` | `FB_TcMessage` | `` |  |
| `s_fbMsgInfo` | `FB_TcMessage` | `` |  |
| `s_fbMsgDebug` | `FB_TcMessage` | `` |  |
| `s_fbMsgTrace` | `FB_TcMessage` | `` |  |
| `s_stFatalEventEntry` | `TcEventEntry` | `TC_EVENTS.GSBF_TcLogger.Event_Fatal` |  |
| `s_stErrorEventEntry` | `TcEventEntry` | `TC_EVENTS.GSBF_TcLogger.Event_Error` |  |
| `s_stWarningEventEntry` | `TcEventEntry` | `TC_EVENTS.GSBF_TcLogger.Event_Warning` |  |
| `s_stInfoEventEntry` | `TcEventEntry` | `TC_EVENTS.GSBF_TcLogger.Event_Info` |  |
| `s_stDebugEventEntry` | `TcEventEntry` | `TC_EVENTS.GSBF_TcLogger.Event_Debug` |  |
| `s_stTraceEventEntry` | `TcEventEntry` | `TC_EVENTS.GSBF_TcLogger.Event_Trace` |  |

## Methods

| Name | Returns |
| ---- | ------- |
| `_m_Init` | `` |
| `_m_InitEvents` | `` |
| `m_AddParam` | `` |
| `m_Finish` | `` |
| `m_InitLog` | `` |
| `m_Main` | `` |

## Properties

| Name | Type |
| ---- | ---- |
| `p_eSeverityLevel` | `E_LogSeverity` |
| `p_sCfgSeparationChars` | `STRING(5)` |
| `p_stDebugEventEntry` | `TcEventEntry` |
| `p_stErrorEventEntry` | `TcEventEntry` |
| `p_stFatalEventEntry` | `TcEventEntry` |
| `p_stInfoEventEntry` | `TcEventEntry` |
| `p_stTraceEventEntry` | `TcEventEntry` |
| `p_stWarningEventEntry` | `TcEventEntry` |
