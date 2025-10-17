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
FUNCTION_BLOCK FB_Light EXTENDS FB_BaseExt IMPLEMENTS ITF_Light
VAR_INPUT
	i_bReqLightOn						: BOOL;							// Request light on 
	i_bReqFlashLight					: BOOL;							// Request light on (flashing) 
END_VAR
VAR_OUTPUT
	q_bStaLightOn						: BOOL;							// Status of the Light in button 
END_VAR
VAR
// Config
	s_itfConfig							: ITF_Light_Config := s_fbConfig;				// Configuration struct as an interface
	{attribute 'hide'}
	s_fbConfig							: FB_Light_Config;

// Statistics
	s_itfStatistics						: ITF_BaseExt_Statistics := s_fbStatistics;
	{attribute 'hide'}
	s_fbStatistics						: FB_BaseExt_Statistics;
	
// Local var
	s_bReqPulseLightOn					: BOOL; 						// Request Light flashing, this variable is flashing
	s_bSetLightOn						: BOOL;
	
// Devices
	s_fbLight							: FB_DigitalOutput;				// Output Light in pushbutton

// Timers
	s_tonFbLightOn 						: TON;
	s_tonFbLightOff 					: TON;
END_VAR
```

## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_bReqLightOn` | `BOOL` | `` | Request light on |
| `i_bReqFlashLight` | `BOOL` | `` | Request light on (flashing) |

## Outputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `q_bStaLightOn` | `BOOL` | `` | Status of the Light in button |

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_itfConfig` | `ITF_Light_Config` | `s_fbConfig` | Configuration struct as an interface |
| `s_fbConfig` | `FB_Light_Config` | `` |  |
| `s_itfStatistics` | `ITF_BaseExt_Statistics` | `s_fbStatistics` | Statistics |
| `s_fbStatistics` | `FB_BaseExt_Statistics` | `` |  |
| `s_bReqPulseLightOn` | `BOOL` | `` | Request Light flashing, this variable is flashing |
| `s_bSetLightOn` | `BOOL` | `` |  |
| `s_fbLight` | `FB_DigitalOutput` | `` | Output Light in pushbutton |
| `s_tonFbLightOn` | `TON` | `` | Timers |
| `s_tonFbLightOff` | `TON` | `` |  |

## Methods

| Name | Returns |
| ---- | ------- |
| `_m_InitInterfaces` | `BOOL;` |
| `_m_Outputs` | `` |
| `m_Main` | `` |

## Properties

| Name | Type |
| ---- | ---- |
| `p_itfConfig` | `` |
