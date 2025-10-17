[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Motor/CM_MotorDol/CM_MotorDol_Base/_Statistics/FB_CM_MotorDol_Base_Statistics.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Motor/CM_MotorDol/CM_MotorDol_Base/_Statistics/FB_CM_MotorDol_Base_Statistics.TcPOU)

# FB_CM_MotorDol_Base_Statistics (FUNCTION_BLOCK)

## Declaration

```st
FUNCTION_BLOCK FB_CM_MotorDol_Base_Statistics EXTENDS FB_CM_Base_Statistics IMPLEMENTS ITF_CM_MotorDol_Base_Statistics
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
| `p_nCntStartFwd` | `= 'call'}` |
| `p_nCntStartRev` | `= 'call'}` |
| `p_tmRunTimeFwd` | `= 'call'}` |
| `p_tmRunTimeRev` | `= 'call'}` |
