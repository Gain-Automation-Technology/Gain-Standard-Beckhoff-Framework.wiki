[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Valve/CM_Valve/_Statistics/FB_CM_Valve_Statistics.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Valve/CM_Valve/_Statistics/FB_CM_Valve_Statistics.TcPOU)

# FB_CM_Valve_Statistics (FUNCTION_BLOCK)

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
| `p_tmMoveOffTime` | `= 'call'}` |
| `p_tmMoveOnTime` | `= 'call'}` |
