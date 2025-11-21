[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

# F_bInRange (FUNCTION)

Source: [GSBF_Common/POUs/5_Auxiliary/F_bInRange.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/F_bInRange.TcPOU)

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
