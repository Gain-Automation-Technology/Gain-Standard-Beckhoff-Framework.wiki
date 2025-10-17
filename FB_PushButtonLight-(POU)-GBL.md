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
FUNCTION_BLOCK FB_PushButtonLight EXTENDS FB_BaseExt IMPLEMENTS ITF_PushButtonLight
VAR_INPUT
	i_bReqLightOn						: BOOL;							// Request light on 
	i_bReqFlashLight					: BOOL;							// Request to flash light 
END_VAR
VAR_OUTPUT
	q_bStaInput							: BOOL;							// Filtered value input (can be inverted) 	
	q_bStaInputRaw						: BOOL;							// Raw value input (can be inverted), without filtering
	q_bStaInputOsr						: BOOL;							// one shot rising edge value input 
	q_bStaInputOsf						: BOOL;							// one shot falling edge value input 
	q_bStaInputRawOsr					: BOOL;							// one shot rising edge raw value input, without filtering
	q_bStaInputRawOsf					: BOOL;							// one shot falling edge raw value input, without filtering
END_VAR

VAR
// Config
	s_itfConfig							: ITF_PushButtonLight_Config := s_fbConfig;	// Configuration struct as an interface
	{attribute 'hide'}
	s_fbConfig							: FB_PushButtonLight_Config;

// Statistics
	s_itfStatistics						: ITF_CM_Base_Statistics := s_fbStatistics;
	{attribute 'hide'}
	s_fbStatistics						: FB_CM_Base_Statistics;
	
// Devices
	s_fbPushButton						: FB_DigitalInput; 				// Input Pushbutton
	s_fbLight							: FB_Light; 					// Output light
END_VAR
```

## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_bReqLightOn` | `BOOL` | `` | Request light on |
| `i_bReqFlashLight` | `BOOL` | `` | Request to flash light |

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
| `s_itfConfig` | `ITF_PushButtonLight_Config` | `s_fbConfig` | Configuration struct as an interface |
| `s_fbConfig` | `FB_PushButtonLight_Config` | `` |  |
| `s_itfStatistics` | `ITF_CM_Base_Statistics` | `s_fbStatistics` | Statistics |
| `s_fbStatistics` | `FB_CM_Base_Statistics` | `` |  |
| `s_fbPushButton` | `FB_DigitalInput` | `` | Input Pushbutton |
| `s_fbLight` | `FB_Light` | `` | Output light |

## Methods

| Name | Returns |
| ---- | ------- |
| `_m_InitInterfaces` | `BOOL;` |
| `_m_Inputs` | `` |
| `m_Main` | `` |

## Properties

| Name | Type |
| ---- | ---- |
| `p_itfConfig` | `` |
