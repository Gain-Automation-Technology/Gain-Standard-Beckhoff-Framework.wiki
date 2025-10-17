[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Base/_Statistics/FB_CM_Base_Statistics.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Base/_Statistics/FB_CM_Base_Statistics.TcPOU)

# FB_CM_Base_Statistics (FUNCTION_BLOCK)

## Declaration

```st
FUNCTION_BLOCK FB_CM_Base_Statistics EXTENDS FB_BaseExt_Statistics IMPLEMENTS ITF_CM_Base_Statistics
VAR PERSISTENT
	s_nCntFaults			: ULINT;
END_VAR
```

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_nCntFaults` | `ULINT` | `` |  |

## Methods

| Name | Returns |
| ---- | ------- |
| `m_IncCntFaults` | `` |
| `m_Reset` | `` |

## Properties

| Name | Type |
| ---- | ---- |
| `p_nCntFaults` | `` |
