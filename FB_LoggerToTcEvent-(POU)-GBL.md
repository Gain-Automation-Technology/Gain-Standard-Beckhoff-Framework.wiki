[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/Logging/FB_LoggerToTcEvent.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/Logging/FB_LoggerToTcEvent.TcPOU)

# FB_LoggerToTcEvent (FUNCTION_BLOCK)

## Description

The FunctionBlock FB_LoggerToOutput is used to log messages/segments to the systems output.
The FB takes the seperation characters as input.
This FB gives the possibility to create a string containing: instance name, method name, multiple parameters with values etc.
This string can then be written to the systems output.

## Declaration

```st
(* The FunctionBlock FB_LoggerToOutput is used to log messages/segments to the systems output.
The FB takes the seperation characters as input.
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
	s_sSeperationChars			: STRING(5) := ', '; //Select '$t' for tab.
	s_eSeverityLevel			: E_LogSeverity;
	
    s_fbMsgFatal  					: FB_TcMessage;	
	s_fbMsgError  					: FB_TcMessage;		
	s_fbMsgWarn	  					: FB_TcMessage;	
	s_fbMsgInfo   					: FB_TcMessage;		
	s_fbMsgDebug   					: FB_TcMessage;	
	s_fbMsgTrace  					: FB_TcMessage;		
	
	s_stFatalEventEntry 			: TcEventEntry := TC_EVENTS.GBL_TcLogger.Event_Fatal;
	s_stErrorEventEntry 			: TcEventEntry := TC_EVENTS.GBL_TcLogger.Event_Error;
	s_stWarningEventEntry 			: TcEventEntry := TC_EVENTS.GBL_TcLogger.Event_Warning;
	s_stInfoEventEntry 				: TcEventEntry := TC_EVENTS.GBL_TcLogger.Event_Info;
	s_stDebugEventEntry 			: TcEventEntry := TC_EVENTS.GBL_TcLogger.Event_Debug;
	s_stTraceEventEntry 			: TcEventEntry := TC_EVENTS.GBL_TcLogger.Event_Trace;	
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
| `s_sSeperationChars` | `STRING(5)` | `', '` | Select '$t' for tab. |
| `s_eSeverityLevel` | [E_LogSeverity](E_LogSeverity-%28DUT%29-GBL) | `` |  |
| `s_fbMsgFatal` | `FB_TcMessage` | `` |  |
| `s_fbMsgError` | `FB_TcMessage` | `` |  |
| `s_fbMsgWarn` | `FB_TcMessage` | `` |  |
| `s_fbMsgInfo` | `FB_TcMessage` | `` |  |
| `s_fbMsgDebug` | `FB_TcMessage` | `` |  |
| `s_fbMsgTrace` | `FB_TcMessage` | `` |  |
| `s_stFatalEventEntry` | `TcEventEntry` | `TC_EVENTS.GBL_TcLogger.Event_Fatal` |  |
| `s_stErrorEventEntry` | `TcEventEntry` | `TC_EVENTS.GBL_TcLogger.Event_Error` |  |
| `s_stWarningEventEntry` | `TcEventEntry` | `TC_EVENTS.GBL_TcLogger.Event_Warning` |  |
| `s_stInfoEventEntry` | `TcEventEntry` | `TC_EVENTS.GBL_TcLogger.Event_Info` |  |
| `s_stDebugEventEntry` | `TcEventEntry` | `TC_EVENTS.GBL_TcLogger.Event_Debug` |  |
| `s_stTraceEventEntry` | `TcEventEntry` | `TC_EVENTS.GBL_TcLogger.Event_Trace` |  |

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
| `p_eSeverityLevel` | `` |
| `p_sCfgSeperationChars` | `` |
| `p_stDebugEventEntry` | `` |
| `p_stErrorEventEntry` | `` |
| `p_stFatalEventEntry` | `` |
| `p_stInfoEventEntry` | `` |
| `p_stTraceEventEntry` | `` |
| `p_stWarningEventEntry` | `` |
