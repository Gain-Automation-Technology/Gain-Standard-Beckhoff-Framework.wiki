[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

# FB_AlarmToPackML (FUNCTION_BLOCK)

Source: [GSBF_Common/POUs/5_Auxiliary/PackML/FB_AlarmToPackML.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/PackML/FB_AlarmToPackML.TcPOU)

## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
| ---- | ---- | -------- | -------------- | ----------- |
| `i_eAlarmState` | Input | `E_Alarm_Severity` | | Severity statusses of all connected alarm handlers |
| `i_itfPackML_Command` | Input | `ITF_PackML_Command` | |  |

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
| `i_eAlarmState` | [E_Alarm_Severity](E_Alarm_Severity-%28DUT%29-GSBF_Common) | `` | Severity statusses of all connected alarm handlers |
| `i_itfPackML_Command` | [ITF_PackML_Command](ITF_PackML_Command-%28ITF%29-GSBF_Common) | `` |  |
