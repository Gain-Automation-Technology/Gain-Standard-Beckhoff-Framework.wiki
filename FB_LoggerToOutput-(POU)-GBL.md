[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/Logging/FB_LoggerToOutput.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/Logging/FB_LoggerToOutput.TcPOU)

# FB_LoggerToOutput (FUNCTION_BLOCK)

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
FUNCTION_BLOCK FB_LoggerToOutput EXTENDS FB_Base IMPLEMENTS ITF_FB_LogWriter
VAR
	s_sLogString: STRING(500);
	s_bAddSeperator: BOOL;

// Property variables -  You must not read or write these directly, use the property!!!
	s_sSeperationChars			: STRING(5) := ', '; //Select '$t' for tab.
	s_eSeverityLevel			: E_LogSeverity;
END_VAR
```

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_sLogString` | `STRING(500)` | `` |  |
| `s_bAddSeperator` | `BOOL` | `` |  |
| `s_sSeperationChars` | `STRING(5)` | `', '` | Select '$t' for tab. |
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
| `p_sCfgSeperationChars` | `` |
