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
FUNCTION_BLOCK FB_LoggerToOutput EXTENDS FB_Base
VAR_INPUT
	i_sSeperationChars		: STRING(5) := ', '; //Select '$t' for tab.
END_VAR
VAR
	s_sLogString: STRING(500);
	s_bFirstParam: BOOL;
END_VAR
```

## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_sSeperationChars` | `STRING(5)` | `', '` | Select '$t' for tab. |

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_sLogString` | `STRING(500)` | `` |  |
| `s_bFirstParam` | `BOOL` | `` |  |

## Methods

| Name | Returns |
| ---- | ------- |
| `_m_AddParam` | `` |
| `m_AddBoolParam` | `` |
| `m_AddIntParam` | `` |
| `m_AddRealParam` | `` |
| `m_AddRealParamRound` | `` |
| `m_AddStringParam` | `` |
| `m_AddUIntParam` | `` |
| `m_AddWordParam` | `` |
| `m_InitEmptyLogString` | `` |
| `m_InitLogString` | `` |
| `m_LogDirect` | `` |
| `m_Main` | `` |
| `m_WriteError` | `` |
| `m_WriteHint` | `` |
| `m_WriteStringAsError` | `` |
| `m_WriteStringAsHint` | `` |
| `m_WriteStringAsWarning` | `` |
| `m_WriteStringToLog` | `` |
| `m_WriteWarning` | `` |
