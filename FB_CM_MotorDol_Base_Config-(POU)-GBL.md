[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Motor/CM_MotorDol/CM_MotorDol_Base/_Config/FB_CM_MotorDol_Base_Config.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Motor/CM_MotorDol/CM_MotorDol_Base/_Config/FB_CM_MotorDol_Base_Config.TcPOU)

# FB_CM_MotorDol_Base_Config (FUNCTION_BLOCK)

## Declaration

```st
FUNCTION_BLOCK FB_CM_MotorDol_Base_Config EXTENDS FB_CM_Base_Config IMPLEMENTS ITF_CM_MotorDol_Base_Config 
VAR
	s_bCfgEnableReverse		: BOOL;
	s_tmCfgOutputStartDelay	: TIME;
	s_tmCfgReversingDelay	: TIME;
	s_tmCfgStartDelay		: TIME;
END_VAR
```

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_bCfgEnableReverse` | `BOOL` | `` |  |
| `s_tmCfgOutputStartDelay` | `TIME` | `` |  |
| `s_tmCfgReversingDelay` | `TIME` | `` |  |
| `s_tmCfgStartDelay` | `TIME` | `` |  |

## Properties

| Name | Type |
| ---- | ---- |
| `p_bCfgEnableReverse` | `` |
| `p_tmCfgOutputStartDelay` | `` |
| `p_tmCfgReversingDelay` | `` |
| `p_tmCfgStartDelay` | `` |
