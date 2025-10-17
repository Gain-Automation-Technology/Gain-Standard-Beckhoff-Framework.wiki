[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Valve/CM_Valve_Base/_Statistics/FB_CM_Valve_Base_Statistics.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Valve/CM_Valve_Base/_Statistics/FB_CM_Valve_Base_Statistics.TcPOU)

# FB_CM_Valve_Base_Statistics (FUNCTION_BLOCK)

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
| `p_nCntOff` | `= 'call'}` |
| `p_nCntOn` | `= 'call'}` |
| `p_nCntRelease` | `= 'call'}` |
