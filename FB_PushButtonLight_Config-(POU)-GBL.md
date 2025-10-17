[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/IO/PushButtonLight/_Config/FB_PushButtonLight_Config.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/IO/PushButtonLight/_Config/FB_PushButtonLight_Config.TcPOU)

# FB_PushButtonLight_Config (FUNCTION_BLOCK)

## Declaration

```st
FUNCTION_BLOCK FB_PushButtonLight_Config EXTENDS FB_BaseExt_Config IMPLEMENTS ITF_PushButtonLight_Config
VAR
	s_itfPushButton			: ITF_DigitalInput_Config;		// Config for digital input push button
	s_itfLIght				: ITF_Light_Config;				// Config for light output
END_VAR
```

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_itfPushButton` | `ITF_DigitalInput_Config` | `` | Config for digital input push button |
| `s_itfLIght` | `ITF_Light_Config` | `` | Config for light output |

## Properties

| Name | Type |
| ---- | ---- |
| `p_itfLight` | `` |
| `p_itfPushButton` | `` |
