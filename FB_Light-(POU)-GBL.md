[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/IO/Light/FB_Light.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/IO/Light/FB_Light.TcPOU)

# FB_Light (FUNCTION_BLOCK)

## Description

This functionblock controls a light.
The Function enables the user to turn a light on or off. It also enables to flash the light with the help of ST_Light_Config. 
The time the light is on and/or off can be set for each.

## Declaration

```st
(* This functionblock controls a light.

The Function enables the user to turn a light on or off. It also enables to flash the light with the help of ST_Light_Config. 
The time the light is on and/or off can be set for each. *)
FUNCTION_BLOCK FB_Light EXTENDS FB_Base
VAR_INPUT
	i_bReqLightOn		: BOOL;									(* Request light on *)
	i_bReqFlashLight	: BOOL;									(* Request light on (flashing) *)
	i_stConfig			: ST_Light_Config;			(* Config Interface *)
END_VAR
VAR_OUTPUT
	q_bStaLightOn		: BOOL;	// status of the Light in button 
END_VAR
VAR
	s_bReqPulseLightOn	: BOOL; // Request Light flashing, this variable is flashing
	s_bSetLightOn		: BOOL;
	
	(* Devices*)
	s_fbLight			: FB_DigitalOutput;	// Output Light in pushbutton

	(* Timer *)
	s_tonFbLightOn 		: TON;
	s_tonFbLightOff 	: TON;
END_VAR
```

## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_bReqLightOn` | `BOOL` | `` | Request light on |
| `i_bReqFlashLight` | `BOOL` | `` | Request light on (flashing) |
| `i_stConfig` | [ST_Light_Config](ST_Light_Config-%28DUT%29-GBL) | `` | Config Interface |

## Outputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `q_bStaLightOn` | `BOOL` | `` | status of the Light in button |

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_bReqPulseLightOn` | `BOOL` | `` | Request Light flashing, this variable is flashing |
| `s_bSetLightOn` | `BOOL` | `` |  |
| `s_fbLight` | `FB_DigitalOutput` | `` | Output Light in pushbutton |
| `s_tonFbLightOn` | `TON` | `` | Timer |
| `s_tonFbLightOff` | `TON` | `` |  |

## Methods

| Name | Returns |
| ---- | ------- |
| `_m_Outputs` | `` |
| `m_Main` | `` |
