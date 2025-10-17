[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/IO/AnalogInput/_Config/FB_AnalogInput_Config.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/IO/AnalogInput/_Config/FB_AnalogInput_Config.TcPOU)

# FB_AnalogInput_Config (FUNCTION_BLOCK)

## Declaration

```st
FUNCTION_BLOCK FB_AnalogInput_Config EXTENDS FB_Analog_Config IMPLEMENTS ITF_AnalogInput_Config
VAR
	s_tmFilterTime		: TIME := T#0MS;		// Filtertime in ms 
END_VAR
```

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_tmFilterTime` | `TIME` | `T#0MS` | Filtertime in ms |

## Properties

| Name | Type |
| ---- | ---- |
| `p_tmFilterTime` | `` |
