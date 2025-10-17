[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/IO/_DUTs/FB_Analog_Config.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/IO/_DUTs/FB_Analog_Config.TcPOU)

# FB_Analog_Config (FUNCTION_BLOCK)

## Declaration

```st
FUNCTION_BLOCK FB_Analog_Config EXTENDS FB_Base IMPLEMENTS ITF_Analog_Config
VAR
    s_fInMin					: LREAL := 0;				//Min value of analogue input in int
	s_fInMax					: LREAL := 32767;			//Max value of analogue input in int
	s_fOutMin					: LREAL := 0;				//Min value of analogue input in int
	s_fOutMax					: LREAL := 32767;			//Max value of analogue input in int
	s_bLimitValToMinMax			: BOOL := TRUE;				//Limit the scaled value to the min max scaled value
END_VAR
```

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_fInMin` | `LREAL` | `0` | Min value of analogue input in int |
| `s_fInMax` | `LREAL` | `32767` | Max value of analogue input in int |
| `s_fOutMin` | `LREAL` | `0` | Min value of analogue input in int |
| `s_fOutMax` | `LREAL` | `32767` | Max value of analogue input in int |
| `s_bLimitValToMinMax` | `BOOL` | `TRUE` | Limit the scaled value to the min max scaled value |

## Properties

| Name | Type |
| ---- | ---- |
| `p_bLimitValToMinMax` | `` |
| `p_fInMax` | `` |
| `p_fInMin` | `` |
| `p_fOutMax` | `` |
| `p_fOutMin` | `` |
