[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Valve/CM_Valve/_Hardware/FB_CM_Valve_Hardware.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Valve/CM_Valve/_Hardware/FB_CM_Valve_Hardware.TcPOU)

# FB_CM_Valve_Hardware (FUNCTION_BLOCK)

## Declaration

```st
FUNCTION_BLOCK FB_CM_Valve_Hardware EXTENDS FB_Base IMPLEMENTS ITF_CM_Valve_Hardware
VAR
	s_fbFbOn						: FB_DigitalInput;
	s_fbFbOff						: FB_DigitalInput;
	s_fbVvOn						: FB_DigitalOutput;
	s_fbVvOff						: FB_DigitalOutput;
END_VAR
```

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_fbFbOn` | `FB_DigitalInput` | `` |  |
| `s_fbFbOff` | `FB_DigitalInput` | `` |  |
| `s_fbVvOn` | `FB_DigitalOutput` | `` |  |
| `s_fbVvOff` | `FB_DigitalOutput` | `` |  |

## Properties

| Name | Type |
| ---- | ---- |
| `p_ItfFbOff` | `` |
| `p_ItfFbOn` | `` |
| `p_itfVvOff` | `` |
| `p_itfVvOn` | `` |
