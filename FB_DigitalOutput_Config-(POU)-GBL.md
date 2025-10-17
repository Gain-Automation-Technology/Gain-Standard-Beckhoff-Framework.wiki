[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/IO/DigitalOutput/_Config/FB_DigitalOutput_Config.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/IO/DigitalOutput/_Config/FB_DigitalOutput_Config.TcPOU)

# FB_DigitalOutput_Config (FUNCTION_BLOCK)

## Declaration

```st
FUNCTION_BLOCK FB_DigitalOutput_Config EXTENDS FB_Base IMPLEMENTS ITF_DigitalOutput_Config
VAR
	s_bCfgInvert		: BOOL := FALSE;		// configuration: invert the input
END_VAR
```

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_bCfgInvert` | `BOOL` | `FALSE` | configuration: invert the input |

## Properties

| Name | Type |
| ---- | ---- |
| `p_bCfgInvert` | `` |
