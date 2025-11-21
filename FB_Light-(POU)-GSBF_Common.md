[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

# FB_Light (FUNCTION_BLOCK)

Source: [GSBF_Common/POUs/5_Auxiliary/IO/Light/FB_Light.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/IO/Light/FB_Light.TcPOU)

## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
| ---- | ---- | -------- | -------------- | ----------- |
| `i_bReqLightOn` | Input | `BOOL` | | Request light on |
| `i_bReqFlashLight` | Input | `BOOL` | | Request light on (flashing) |
| `q_bStaLightOn` | Output | `BOOL` | | Status of the Light in button |
| `m_Main` | Method | `` | | Main method of the FB |
| `p_itfConfig` | Property | `ITF_Light_Config` | | Gets the interface to the configuration |
| `p_sInstancePath` | Property | `T_MaxString` | FB_Base |  |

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
| `s_itfConfig` | [ITF_Light_Config](ITF_Light_Config-%28ITF%29-GSBF_Common) | `s_fbConfig` | Configuration struct as an interface |
| `s_fbConfig` | [FB_Light_Config](FB_Light_Config-%28POU%29-GSBF_Common) | `` |  |
| `s_itfStatistics` | [ITF_BaseExt_Statistics](ITF_BaseExt_Statistics-%28ITF%29-GSBF_Common) | `s_fbStatistics` | Statistics |
| `s_fbStatistics` | [FB_BaseExt_Statistics](FB_BaseExt_Statistics-%28POU%29-GSBF_Common) | `` |  |
| `s_bReqPulseLightOn` | `BOOL` | `` | Request Light flashing, this variable is flashing |
| `s_bSetLightOn` | `BOOL` | `` |  |
| `s_fbLight` | [FB_DigitalOutput](FB_DigitalOutput-%28POU%29-GSBF_Common) | `` | Output Light in pushbutton |
| `s_tonFbLightOn` | `TON` | `` | Timers |
| `s_tonFbLightOff` | `TON` | `` |  |

## Methods

| Name | Returns |
| ---- | ------- |
| `_m_InitInterfaces` | `BOOL` |
| `_m_Outputs` | `` |
| `m_Main` | `` |

## Properties

| Name | Type |
| ---- | ---- |
| `p_itfConfig` | `ITF_Light_Config` |
