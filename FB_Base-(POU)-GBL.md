[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/Base/FB_Base.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/Base/FB_Base.TcPOU)

# FB_Base (FUNCTION_BLOCK)

## Description

This FB is the Base for other FB's.

## Declaration

```st
(* This FB is the Base for other FB's. *)
FUNCTION_BLOCK FB_Base IMPLEMENTS ITF_Base
VAR
	s_bInitDone					: BOOL := FALSE;			(* Init is done *)
	s_fbInstancePath			: FB_ReadInstanceName;		(* Read the name of the instance *)
END_VAR
```

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_bInitDone` | `BOOL` | `FALSE` | Init is done |
| `s_fbInstancePath` | `FB_ReadInstanceName` | `` | Read the name of the instance |

## Methods

| Name | Returns |
| ---- | ------- |
| `_m_CheckInitialization` | `` |
| `_m_Init` | `` |
| `m_Main` | `` |

## Properties

| Name | Type |
| ---- | ---- |
| `p_sInstancePath` | `= 'call'}` |
