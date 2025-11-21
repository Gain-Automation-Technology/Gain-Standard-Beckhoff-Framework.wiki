[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

# F_bInWindow (FUNCTION)

Source: [GSBF_Common/POUs/5_Auxiliary/F_bInWindow.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/F_bInWindow.TcPOU)

## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
| ---- | ---- | -------- | -------------- | ----------- |
| `i_fCmdValue` | Input | `LREAL` | | Commanded value |
| `i_fActValue` | Input | `LREAL` | | Actual value |
| `i_fWindowSize` | Input | `LREAL` | | Window size |

## Description

Function that checks whether actual value (=i_fActValue) is 
at commanded value (= i_fCmdValue) within the window marging (= i_fWindowSize).
Formula: i_fActValue <= i_fCmdValue + (i_fWindowSize / 2.0) AND i_fActValue >= i_fCmdValue - (i_fWindowSize / 2.0)
Returns TRUE if in range, FALSE if not.

## Declaration

```st
(* Function that checks whether actual value (=i_fActValue) is 
at commanded value (= i_fCmdValue) within the window marging (= i_fWindowSize).
Formula: i_fActValue <= i_fCmdValue + (i_fWindowSize / 2.0) AND i_fActValue >= i_fCmdValue - (i_fWindowSize / 2.0)
Returns TRUE if in range, FALSE if not.
*)
FUNCTION F_bInWindow : BOOL
VAR_INPUT
	i_fCmdValue			: LREAL;	// Commanded value
	i_fActValue			: LREAL;	// Actual value
	i_fWindowSize		: LREAL;	// Window size
END_VAR
VAR
END_VAR
```

## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_fCmdValue` | `LREAL` | `` | Commanded value |
| `i_fActValue` | `LREAL` | `` | Actual value |
| `i_fWindowSize` | `LREAL` | `` | Window size |
