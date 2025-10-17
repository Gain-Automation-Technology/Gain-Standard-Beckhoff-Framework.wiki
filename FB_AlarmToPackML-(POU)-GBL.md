[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/PackML/FB_AlarmToPackML.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/PackML/FB_AlarmToPackML.TcPOU)

# FB_AlarmToPackML (FUNCTION_BLOCK)

## Class Diagram

```mermaid
classDiagram
    class FB_AlarmToPackML {
        +i_eAlarmState
        +i_itfPackML_Command
    }
```

## Total Members Overview

| Name | Type | Member Type | Description |
| ---- | ---- | ----------- | ----------- |
| `i_eAlarmState` |`E_Alarm_Severity`| Input | Severity statusses of all connected alarm handlers |
| `i_itfPackML_Command` |`ITF_PackML_Command`| Input |  |

## Description

Function to convert alarm state(s) to PackML actions

## Declaration

```st
(* Function to convert alarm state(s) to PackML actions
*)
FUNCTION_BLOCK FB_AlarmToPackML EXTENDS fb_base
VAR_INPUT
	i_eAlarmState					: E_Alarm_Severity;		// Severity statusses of all connected alarm handlers
	i_itfPackML_Command				: ITF_PackML_Command;
END_VAR
```

## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_eAlarmState` | [E_Alarm_Severity](E_Alarm_Severity-%28DUT%29-GBL) | `` | Severity statusses of all connected alarm handlers |
| `i_itfPackML_Command` | `ITF_PackML_Command` | `` |  |
