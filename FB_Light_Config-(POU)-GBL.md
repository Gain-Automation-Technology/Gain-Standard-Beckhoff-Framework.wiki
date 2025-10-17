[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/IO/Light/_Config/FB_Light_Config.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/IO/Light/_Config/FB_Light_Config.TcPOU)

# FB_Light_Config (FUNCTION_BLOCK)

## Declaration

```st
FUNCTION_BLOCK FB_Light_Config EXTENDS FB_BaseExt_Config IMPLEMENTS ITF_Light_Config
VAR
	s_itfLight					: ITF_DigitalOutput_Config;		(* Config for digital output light *)
	s_tmCfgFlashTimeOn			: TIME := T#500MS;				(* Time flash on *)
	s_tmCfgFlashTimeOff			: TIME := T#500MS;				(* Time flash off *)
END_VAR
```

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_itfLight` | `ITF_DigitalOutput_Config` | `` | Config for digital output light |
| `s_tmCfgFlashTimeOn` | `TIME` | `T#500MS` | Time flash on |
| `s_tmCfgFlashTimeOff` | `TIME` | `T#500MS` | Time flash off |

## Properties

| Name | Type |
| ---- | ---- |
| `p_itfLight` | `` |
| `p_tmCfgFlashTimeOff` | `` |
| `p_tmCfgFlashTimeOn` | `` |
