[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Motor/CM_MotorVFD/CM_MotorVFD_Base/_DUTs/FB_CM_MotorVFD_Base_Config.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Motor/CM_MotorVFD/CM_MotorVFD_Base/_DUTs/FB_CM_MotorVFD_Base_Config.TcPOU)

# FB_CM_MotorVFD_Base_Config (FUNCTION_BLOCK)

## Declaration

```st
FUNCTION_BLOCK FB_CM_MotorVFD_Base_Config EXTENDS FB_CM_Base_Config
VAR
	s_bCfgAlwReverse		: BOOL := TRUE;
	s_bCfgInvertRotation	: BOOL := FALSE;
	s_fCfgJogSpeed_Fast		: LREAL;
	s_fCfgJogSpeed_Slow		: LREAL;
	s_fCfgVelocityWindowSize	: LREAL;
	s_stCfgAlmInvalidVelocity	: ST_AlarmHandler_Config;
	s_stCfgAlmReverseNotAllowed	: ST_AlarmHandler_Config;
END_VAR
```

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_bCfgAlwReverse` | `BOOL` | `TRUE` |  |
| `s_bCfgInvertRotation` | `BOOL` | `FALSE` |  |
| `s_fCfgJogSpeed_Fast` | `LREAL` | `` |  |
| `s_fCfgJogSpeed_Slow` | `LREAL` | `` |  |
| `s_fCfgVelocityWindowSize` | `LREAL` | `` |  |
| `s_stCfgAlmInvalidVelocity` | `ST_AlarmHandler_Config` | `` |  |
| `s_stCfgAlmReverseNotAllowed` | `ST_AlarmHandler_Config` | `` |  |

## Properties

| Name | Type |
| ---- | ---- |
| `p_bCfgAlwReverse` | `BOOL` |
| `p_bCfgInvertRotation` | `BOOL` |
| `p_fCfgJogSpeed_Fast` | `LREAL` |
| `p_fCfgJogSpeed_Slow` | `LREAL` |
| `p_fCfgVelocityWindowSize` | `LREAL` |
| `p_rstCfgAlmInvalidVelocity` | `REFERENCE TO ST_AlarmHandler_Config` |
| `p_rstCfgAlmReverseNotAllowed` | `REFERENCE TO ST_AlarmHandler_Config` |
