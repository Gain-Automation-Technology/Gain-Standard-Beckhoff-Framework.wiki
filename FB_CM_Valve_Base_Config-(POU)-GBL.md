[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Valve/CM_Valve_Base/_Config/FB_CM_Valve_Base_Config.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Valve/CM_Valve_Base/_Config/FB_CM_Valve_Base_Config.TcPOU)

# FB_CM_Valve_Base_Config (FUNCTION_BLOCK)

## Declaration

```st
FUNCTION_BLOCK FB_CM_Valve_Base_Config EXTENDS FB_CM_Base_Config IMPLEMENTS ITF_CM_Valve_Base_Config
VAR
	s_bCfgBiStable			: BOOL;
	s_tmCfgBiStableDelay	: TIME; 
	s_bCfgStateOnError		: E_CM_Valve_Base_StateOnError_Type; 
END_VAR
```

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_bCfgBiStable` | `BOOL` | `` |  |
| `s_tmCfgBiStableDelay` | `TIME` | `` |  |
| `s_bCfgStateOnError` | [E_CM_Valve_Base_StateOnError_Type](E_CM_Valve_Base_StateOnError_Type-%28DUT%29-GBL) | `` |  |

## Properties

| Name | Type |
| ---- | ---- |
| `p_bCfgBiStable` | `` |
| `p_bCfgStateOnError` | `` |
| `p_tmCfgBiStableDelay` | `` |
