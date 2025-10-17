[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/Base/FB_BaseExt.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/Base/FB_BaseExt.TcPOU)

# FB_BaseExt (FUNCTION_BLOCK)

## Description

This FB is the Base for other FB's.

## Declaration

```st
(* This FB is the Base for other FB's. *)
FUNCTION_BLOCK FB_BaseExt EXTENDS FB_Base IMPLEMENTS ITF_Base
VAR
	s_bInitInterfacesDone		: BOOL := FALSE;

// Statistics
	s_itfStatistics_fbBase		: ITF_BaseExt_Statistics;
	{attribute 'hide'}
	s_fbStatistics_fbBase		: FB_BaseExt_Statistics; 
	
// Config
	s_itfConfig_fbBase			: ITF_BaseExt_Config;
	{attribute 'hide'}
	s_fbConfig_fbBase			: FB_BaseExt_Config; 
END_VAR
```

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_bInitInterfacesDone` | `BOOL` | `FALSE` |  |
| `s_itfStatistics_fbBase` | `ITF_BaseExt_Statistics` | `` | Statistics |
| `s_fbStatistics_fbBase` | `FB_BaseExt_Statistics` | `` |  |
| `s_itfConfig_fbBase` | `ITF_BaseExt_Config` | `` | Config |
| `s_fbConfig_fbBase` | `FB_BaseExt_Config` | `` |  |

## Methods

| Name | Returns |
| ---- | ------- |
| `_m_CheckInitialization` | `` |
| `_m_InitInterfaces` | `BOOL;` |
