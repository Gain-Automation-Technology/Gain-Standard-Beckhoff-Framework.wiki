[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/IO/PushButtonLight/FB_PushButtonLight.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/IO/PushButtonLight/FB_PushButtonLight.TcPOU)

# FB_PushButtonLight (FUNCTION_BLOCK)

## Description

This functionblock reads a pushbutton containing a light.
The Function reads the input of the pushbutton. It can also invert and/or add time delays to the digital input.
Additionally, it can turn the light on/off or flash the light (ST_PushButtonLight_Config).

## Declaration

```st
(* This functionblock reads a pushbutton containing a light.

The Function reads the input of the pushbutton. It can also invert and/or add time delays to the digital input.
Additionally, it can turn the light on/off or flash the light (ST_PushButtonLight_Config). *)
FUNCTION_BLOCK FB_PushButtonLight EXTENDS FB_Base
VAR_INPUT
	i_bReqLightOn		: BOOL;												(* Request light on *)
	i_bReqFlashLight	: BOOL;												(* Request to flash light *)
	i_stConfig			: ST_PushButtonLight_Config;			(* Config Interface *)
END_VAR
VAR_OUTPUT
	q_bStaInput			: 	BOOL;	// Filtered value input (can be inverted) 	
	q_bStaInputRaw		: 	BOOL;	// Raw value input (can be inverted), without filtering
	q_bStaInputOsr		: 	BOOL;	// one shot rising edge value input 
	q_bStaInputOsf		: 	BOOL;	// one shot falling edge value input 
	q_bStaInputRawOsr	: 	BOOL;	// one shot rising edge raw value input, without filtering
	q_bStaInputRawOsf	: 	BOOL;	// one shot falling edge raw value input, without filtering
END_VAR

VAR
	(* IO *)
	s_fbPushButton		: FB_DigitalInput; 	// Input Pushbutton
	s_fbLight			: FB_Light; 		// Output light
END_VAR
```

## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_bReqLightOn` | `BOOL` | `` | Request light on |
| `i_bReqFlashLight` | `BOOL` | `` | Request to flash light |
| `i_stConfig` | [ST_PushButtonLight_Config](ST_PushButtonLight_Config-%28DUT%29-GBL) | `` | Config Interface |

## Outputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `q_bStaInput` | `BOOL` | `` | Filtered value input (can be inverted) |
| `q_bStaInputRaw` | `BOOL` | `` | Raw value input (can be inverted), without filtering |
| `q_bStaInputOsr` | `BOOL` | `` | one shot rising edge value input |
| `q_bStaInputOsf` | `BOOL` | `` | one shot falling edge value input |
| `q_bStaInputRawOsr` | `BOOL` | `` | one shot rising edge raw value input, without filtering |
| `q_bStaInputRawOsf` | `BOOL` | `` | one shot falling edge raw value input, without filtering |

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_fbPushButton` | `FB_DigitalInput` | `` | Input Pushbutton |
| `s_fbLight` | `FB_Light` | `` | Output light |

## Methods

| Name | Returns |
| ---- | ------- |
| `_m_Inputs` | `` |
| `m_Main` | `` |
