[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

# FB_CM_ValveAnalog_Statistics (FUNCTION_BLOCK)

Source: [GSBF_Common/POUs/4_Control_Modules/Valve/CM_ValveAnalog/_Statistics/FB_CM_ValveAnalog_Statistics.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Valve/CM_ValveAnalog/_Statistics/FB_CM_ValveAnalog_Statistics.TcPOU)

## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
| ---- | ---- | -------- | -------------- | ----------- |
| `m_Reset` | Method | `` | | Reset state |
| `m_SetMovingTime` | Method | `` | | Set moving time |
| `p_tmMoving` | Property | `TIME` | |  |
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
FUNCTION_BLOCK FB_CM_ValveAnalog_Statistics EXTENDS FB_CM_Valve_Base_Statistics IMPLEMENTS ITF_CM_ValveAnalog_Statistics
VAR PERSISTENT
	s_tmMoving		: TIME;	// The duration for the valve to have moved
END_VAR
```

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_tmMoving` | `TIME` | `` | The duration for the valve to have moved |

## Methods

| Name | Returns |
| ---- | ------- |
| `m_Reset` | `` |
| `m_SetMovingTime` | `` |

## Properties

| Name | Type |
| ---- | ---- |
| `p_tmMoving` | `TIME` |
