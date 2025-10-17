[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/F_bInRange.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/F_bInRange.TcPOU)

# F_bInRange (FUNCTION)

## Class Diagram

```mermaid
classDiagram
    class F_bInRange {
    }
```

## Total Members Overview

| Name | Type | Member Type | Description |
| ---- | ---- | ----------- | ----------- |

## Description

Function that checks whether i_fVar is between (in range of) i_fMin and i_fMax.
Returns TRUE if in range, FALSE if not or if range invalid.

## Declaration

```st
(* Function that checks whether i_fVar is between (in range of) i_fMin and i_fMax.
Returns TRUE if in range, FALSE if not or if range invalid. *)
FUNCTION F_bInRange : BOOL
VAR_INPUT
	i_fMin: LREAL;		// Minimum value
	i_fMax: LREAL;		// Maximum value
	i_fVar: LREAL;		// Given value
END_VAR
```

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_fMin` | `LREAL` | `` | Minimum value |
| `i_fMax` | `LREAL` | `` | Maximum value |
| `i_fVar` | `LREAL` | `` | Given value |
