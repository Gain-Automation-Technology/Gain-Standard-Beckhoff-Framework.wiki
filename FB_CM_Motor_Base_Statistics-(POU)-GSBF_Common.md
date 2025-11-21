[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

# FB_CM_Motor_Base_Statistics (FUNCTION_BLOCK)

Source: [GSBF_Common/POUs/4_Control_Modules/Motor/CM_Motor_Base/_Statistics/FB_CM_Motor_Base_Statistics.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Motor/CM_Motor_Base/_Statistics/FB_CM_Motor_Base_Statistics.TcPOU)

## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
| ---- | ---- | -------- | -------------- | ----------- |
| `m_AddRunTimeFwd` | Method | `` | | Add run time fwd |
| `m_AddRunTimeRev` | Method | `` | | Add run time rev |
| `m_IncStartFwd` | Method | `` | | Inc start fwd |
| `m_IncStartRev` | Method | `` | | Inc start rev |
| `m_Reset` | Method | `` | | Reset state |
| `p_nCntStartFwd` | Property | `ULINT` | |  |
| `p_nCntStartRev` | Property | `ULINT` | |  |
| `p_tmRunTimeFwd` | Property | `LTIME` | |  |
| `p_tmRunTimeRev` | Property | `LTIME` | |  |
| `m_IncCntFaults` | Method | `` | FB_CM_Base_Statistics | Inc cnt faults |
| `m_Main` | Method | `` | FB_Base | Main method of the FB |
| `p_nCntFaults` | Property | `ULINT` | FB_CM_Base_Statistics | Get/Set configuration |
| `p_sInstancePath` | Property | `T_MaxString` | FB_Base |  |

## Declaration

```st
FUNCTION_BLOCK FB_CM_Motor_Base_Statistics EXTENDS FB_CM_Base_Statistics IMPLEMENTS ITF_CM_Motor_Base_Statistics
VAR PERSISTENT
	s_nCntStartFwd 		: ULINT;
	s_nCntStartRev 		: ULINT;
	s_tmRunTimeFwd		: LTIME;
	s_tmRunTimeRev		: LTIME;
END_VAR
```

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_nCntStartFwd` | `ULINT` | `` |  |
| `s_nCntStartRev` | `ULINT` | `` |  |
| `s_tmRunTimeFwd` | `LTIME` | `` |  |
| `s_tmRunTimeRev` | `LTIME` | `` |  |

## Methods

| Name | Returns |
| ---- | ------- |
| `m_AddRunTimeFwd` | `` |
| `m_AddRunTimeRev` | `` |
| `m_IncStartFwd` | `` |
| `m_IncStartRev` | `` |
| `m_Reset` | `` |

## Properties

| Name | Type |
| ---- | ---- |
| `p_nCntStartFwd` | `ULINT` |
| `p_nCntStartRev` | `ULINT` |
| `p_tmRunTimeFwd` | `LTIME` |
| `p_tmRunTimeRev` | `LTIME` |
