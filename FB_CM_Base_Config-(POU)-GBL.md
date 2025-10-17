[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Base/_Config/FB_CM_Base_Config.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Base/_Config/FB_CM_Base_Config.TcPOU)

# FB_CM_Base_Config (FUNCTION_BLOCK)

## Declaration

```st
FUNCTION_BLOCK FB_CM_Base_Config EXTENDS FB_BaseExt_Config IMPLEMENTS ITF_CM_Base_Config
VAR
	s_bCfgEnable			: BOOL	:= TRUE;
	s_stCfgEventEntry		: TcEventEntry;
END_VAR
```

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_bCfgEnable` | `BOOL` | `TRUE` |  |
| `s_stCfgEventEntry` | `TcEventEntry` | `` |  |

## Properties

| Name | Type |
| ---- | ---- |
| `p_bCfgEnable` | `` |
| `p_stCfgEventEntry` | `` |
