[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/IO/DigitalInput/_Config/FB_DigitalInput_Config.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/IO/DigitalInput/_Config/FB_DigitalInput_Config.TcPOU)

# FB_DigitalInput_Config (FUNCTION_BLOCK)

## Declaration

```st
FUNCTION_BLOCK FB_DigitalInput_Config EXTENDS FB_BaseExt_Config IMPLEMENTS ITF_DigitalInput_Config
VAR
	s_bCfgInvert		: BOOL := FALSE;		// Configuration: invert the input
	s_tmOnDelay			: TIME := T#0MS;		// Ondelay in ms 
	s_tmOffDelay		: TIME := T#0MS;		// Offdelay in ms
END_VAR
```

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_bCfgInvert` | `BOOL` | `FALSE` | Configuration: invert the input |
| `s_tmOnDelay` | `TIME` | `T#0MS` | Ondelay in ms |
| `s_tmOffDelay` | `TIME` | `T#0MS` | Offdelay in ms |

## Properties

| Name | Type |
| ---- | ---- |
| `p_bCfgInvert` | `` |
| `p_tmOffDelay` | `` |
| `p_tmOnDelay` | `` |
