[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

# FB_CM_Valve_Statistics (FUNCTION_BLOCK)

Source: [GSBF_Common/POUs/4_Control_Modules/Valve/CM_Valve/_Statistics/FB_CM_Valve_Statistics.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Valve/CM_Valve/_Statistics/FB_CM_Valve_Statistics.TcPOU)

## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
| ---- | ---- | -------- | -------------- | ----------- |
| `m_Reset` | Method | `` | | Reset state |
| `m_SetMoveOffTime` | Method | `` | | Set move off time |
| `m_SetMoveOnTime` | Method | `` | | Set move on time |
| `p_tmMoveOffTime` | Property | `TIME` | |  |
| `p_tmMoveOnTime` | Property | `TIME` | |  |
| `m_IncOff` | Method | `` | FB_CM_Valve_Base_Statistics | Inc off |
| `m_IncOn` | Method | `` | FB_CM_Valve_Base_Statistics | Inc on |
| `m_IncRelease` | Method | `` | FB_CM_Valve_Base_Statistics | Inc release |
| `m_IncCntFaults` | Method | `` | FB_CM_Base_Statistics | Inc cnt faults |
| `m_Main` | Method | `` | FB_Base | Main method of the FB |
| `p_nCntOff` | Property | `ULINT` | FB_CM_Valve_Base_Statistics |  |
| `p_nCntOn` | Property | `ULINT` | FB_CM_Valve_Base_Statistics |  |
| `p_nCntRelease` | Property | `ULINT` | FB_CM_Valve_Base_Statistics |  |
| `p_nCntFaults` | Property | `ULINT` | FB_CM_Base_Statistics | Get/Set configuration |
| `p_sInstancePath` | Property | `T_MaxString` | FB_Base |  |

## Declaration

```st
FUNCTION_BLOCK FB_CM_Valve_Statistics EXTENDS FB_CM_Valve_Base_Statistics IMPLEMENTS ITF_CM_Valve_Statistics
VAR PERSISTENT
	s_tmMoveOffTime		: TIME;	// The duration for the cylinder to reach ON position of the last movement
	s_tmMoveOnTime		: TIME;	// The duration for the cylinder to reach OFF position of the last movement
END_VAR
```

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_tmMoveOffTime` | `TIME` | `` | The duration for the cylinder to reach ON position of the last movement |
| `s_tmMoveOnTime` | `TIME` | `` | The duration for the cylinder to reach OFF position of the last movement |

## Methods

| Name | Returns |
| ---- | ------- |
| `m_Reset` | `` |
| `m_SetMoveOffTime` | `` |
| `m_SetMoveOnTime` | `` |

## Properties

| Name | Type |
| ---- | ---- |
| `p_tmMoveOffTime` | `TIME` |
| `p_tmMoveOnTime` | `TIME` |
