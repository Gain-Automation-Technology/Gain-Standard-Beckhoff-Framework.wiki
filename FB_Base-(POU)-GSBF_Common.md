[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

# FB_Base (FUNCTION_BLOCK)

Source: [GSBF_Common/POUs/5_Auxiliary/Base/FB_Base.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/Base/FB_Base.TcPOU)

## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
| ---- | ---- | -------- | -------------- | ----------- |
| `m_Main` | Method | `` | | Main method of the FB |
| `p_sInstancePath` | Property | `T_MaxString` | |  |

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
| `s_fbInstancePath` | [FB_ReadInstanceName](FB_ReadInstanceName-%28POU%29-GSBF_Common) | `` | Read the name of the instance |

## Methods

| Name | Returns |
| ---- | ------- |
| `_m_CheckInitialization` | `` |
| `_m_Init` | `` |
| `m_Main` | `` |

## Properties

| Name | Type |
| ---- | ---- |
| `p_sInstancePath` | `T_MaxString` |
