[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/StackLight/_Config/FB_StackLight_Config.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/StackLight/_Config/FB_StackLight_Config.TcPOU)

# FB_StackLight_Config (FUNCTION_BLOCK)

## Declaration

```st
FUNCTION_BLOCK FB_StackLight_Config EXTENDS FB_BaseExt_Config IMPLEMENTS ITF_StackLight_Config
VAR
	// Digital outputs
	s_itfDoStackLight_Red				: ITF_DigitalOutput_Config;
	s_itfDoStackLight_Orange			: ITF_DigitalOutput_Config;
	s_itfDoStackLight_Blue				: ITF_DigitalOutput_Config;
	s_itfDoStackLight_Green				: ITF_DigitalOutput_Config;
	s_itfDoStackLight_White				: ITF_DigitalOutput_Config;
	s_itfDoHorn							: ITF_DigitalOutput_Config;
	
	// Others
	s_tmStackLight_FlashTime			: TIME := T#500MS;	// Duration of a flash of the stacklights.
	
END_VAR
```

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_itfDoStackLight_Red` | `ITF_DigitalOutput_Config` | `` | Digital outputs |
| `s_itfDoStackLight_Orange` | `ITF_DigitalOutput_Config` | `` |  |
| `s_itfDoStackLight_Blue` | `ITF_DigitalOutput_Config` | `` |  |
| `s_itfDoStackLight_Green` | `ITF_DigitalOutput_Config` | `` |  |
| `s_itfDoStackLight_White` | `ITF_DigitalOutput_Config` | `` |  |
| `s_itfDoHorn` | `ITF_DigitalOutput_Config` | `` |  |
| `s_tmStackLight_FlashTime` | `TIME` | `T#500MS` | Duration of a flash of the stacklights. |

## Properties

| Name | Type |
| ---- | ---- |
| `p_itfDoHorn` | `` |
| `p_itfDoStackLight_Blue` | `` |
| `p_itfDoStackLight_Green` | `` |
| `p_itfDoStackLight_Orange` | `` |
| `p_itfDoStackLight_Red` | `` |
| `p_itfDoStackLight_White` | `` |
| `p_tmStackLight_FlashTime` | `` |
