[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Motor/CM_MotorVFD/CM_MotorVFD_Base/_DUTs/FB_CM_MotorVFD_Base_Statistics.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Motor/CM_MotorVFD/CM_MotorVFD_Base/_DUTs/FB_CM_MotorVFD_Base_Statistics.TcPOU)

# FB_CM_MotorVFD_Base_Statistics (FUNCTION_BLOCK)

## Declaration

```st
FUNCTION_BLOCK FB_CM_MotorVFD_Base_Statistics EXTENDS FB_CM_Base_Statistics
VAR
	s_nCntStartFwd			: ULINT;
	s_nCntStartRev			: ULINT;
	s_nCntStop				: ULINT;
END_VAR
```

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_nCntStartFwd` | `ULINT` | `` |  |
| `s_nCntStartRev` | `ULINT` | `` |  |
| `s_nCntStop` | `ULINT` | `` |  |

## Properties

| Name | Type |
| ---- | ---- |
| `p_nCntStartFwd` | `ULINT` |
| `p_nCntStartRev` | `ULINT` |
| `p_nCntStop` | `ULINT` |
