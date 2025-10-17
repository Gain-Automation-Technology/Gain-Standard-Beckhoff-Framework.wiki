[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/F_bInWindow.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/F_bInWindow.TcPOU)

# F_bInWindow (FUNCTION)

## Class Diagram

```mermaid
classDiagram
    class F_bInWindow {
        +i_fCmdValue
        +i_fActValue
        +i_fWindowSize
    }
```

## Total Members Overview

| Name | Type | Member Type | Description |
| ---- | ---- | ----------- | ----------- |
| `i_fCmdValue` |`LREAL`| Input | Commanded value |
| `i_fActValue` |`LREAL`| Input | Actual value |
| `i_fWindowSize` |`LREAL`| Input | Window size |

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
