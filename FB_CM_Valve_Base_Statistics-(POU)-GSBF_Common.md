[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

# FB_CM_Valve_Base_Statistics (FUNCTION_BLOCK)

Source: [GSBF_Common/POUs/4_Control_Modules/Valve/CM_Valve_Base/_Statistics/FB_CM_Valve_Base_Statistics.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Valve/CM_Valve_Base/_Statistics/FB_CM_Valve_Base_Statistics.TcPOU)

## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
| ---- | ---- | -------- | -------------- | ----------- |
| `m_IncOff` | Method | `` | | Inc off |
| `m_IncOn` | Method | `` | | Inc on |
| `m_IncRelease` | Method | `` | | Inc release |
| `m_Reset` | Method | `` | | Reset state |
| `p_nCntOff` | Property | `ULINT` | |  |
| `p_nCntOn` | Property | `ULINT` | |  |
| `p_nCntRelease` | Property | `ULINT` | |  |
| `m_IncCntFaults` | Method | `` | FB_CM_Base_Statistics | Inc cnt faults |
| `m_Main` | Method | `` | FB_Base | Main method of the FB |
| `p_nCntFaults` | Property | `ULINT` | FB_CM_Base_Statistics | Get/Set configuration |
| `p_sInstancePath` | Property | `T_MaxString` | FB_Base |  |

## Declaration

```st
FUNCTION_BLOCK FB_CM_Valve_Base_Statistics EXTENDS FB_CM_Base_Statistics IMPLEMENTS ITF_CM_Valve_Base_Statistics
VAR
	s_nCntOn			: ULINT;
	s_nCntOff			: ULINT;
	s_nCntRelease		: ULINT;
END_VAR
```

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_nCntOn` | `ULINT` | `` |  |
| `s_nCntOff` | `ULINT` | `` |  |
| `s_nCntRelease` | `ULINT` | `` |  |

## Methods

| Name | Returns |
| ---- | ------- |
| `m_IncOff` | `` |
| `m_IncOn` | `` |
| `m_IncRelease` | `` |
| `m_Reset` | `` |

## Properties

| Name | Type |
| ---- | ---- |
| `p_nCntOff` | `ULINT` |
| `p_nCntOn` | `ULINT` |
| `p_nCntRelease` | `ULINT` |
