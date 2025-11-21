[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

# FB_BaseExt (FUNCTION_BLOCK)

Source: [GSBF_Common/POUs/5_Auxiliary/Base/FB_BaseExt.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/Base/FB_BaseExt.TcPOU)

## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
| ---- | ---- | -------- | -------------- | ----------- |
| `m_Main` | Method | `` | FB_Base | Main method of the FB |
| `p_sInstancePath` | Property | `T_MaxString` | FB_Base |  |

## Description

This FB is the Base for other FB's.

## Declaration

```st
(* This FB is the Base for other FB's. *)
FUNCTION_BLOCK FB_BaseExt EXTENDS FB_Base IMPLEMENTS ITF_Base
VAR
	s_bInitInterfacesDone		: BOOL := FALSE;

// Statistics
	s_itfStatistics_fbBaseExt		: ITF_BaseExt_Statistics;
	{attribute 'hide'}
	s_fbStatistics_fbBaseExt		: FB_BaseExt_Statistics; 
	
// Config
	s_itfConfig_fbBaseExt			: ITF_BaseExt_Config;
	{attribute 'hide'}
	s_fbConfig_fbBaseExt			: FB_BaseExt_Config; 
END_VAR
```

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_bInitInterfacesDone` | `BOOL` | `FALSE` |  |
| `s_itfStatistics_fbBaseExt` | [ITF_BaseExt_Statistics](ITF_BaseExt_Statistics-%28ITF%29-GSBF_Common) | `` | Statistics |
| `s_fbStatistics_fbBaseExt` | [FB_BaseExt_Statistics](FB_BaseExt_Statistics-%28POU%29-GSBF_Common) | `` |  |
| `s_itfConfig_fbBaseExt` | [ITF_BaseExt_Config](ITF_BaseExt_Config-%28ITF%29-GSBF_Common) | `` | Config |
| `s_fbConfig_fbBaseExt` | [FB_BaseExt_Config](FB_BaseExt_Config-%28POU%29-GSBF_Common) | `` |  |

## Methods

| Name | Returns |
| ---- | ------- |
| `_m_CheckInitialization` | `` |
| `_m_InitInterfaces` | `BOOL` |
