[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

# FB_CM_Base_Statistics (FUNCTION_BLOCK)

Source: [GSBF_Common/POUs/4_Control_Modules/Base/_Statistics/FB_CM_Base_Statistics.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Base/_Statistics/FB_CM_Base_Statistics.TcPOU)

## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
| ---- | ---- | -------- | -------------- | ----------- |
| `m_IncCntFaults` | Method | `` | | Inc cnt faults |
| `m_Reset` | Method | `` | | Reset state |
| `p_nCntFaults` | Property | `ULINT` | | Get/Set configuration |
| `m_Main` | Method | `` | FB_Base | Main method of the FB |
| `p_sInstancePath` | Property | `T_MaxString` | FB_Base |  |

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
| `p_nCntFaults` | `ULINT` |
