[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

# FB_PushButtonLight (FUNCTION_BLOCK)

Source: [GSBF_Common/POUs/5_Auxiliary/IO/PushButtonLight/FB_PushButtonLight.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/IO/PushButtonLight/FB_PushButtonLight.TcPOU)

## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
| ---- | ---- | -------- | -------------- | ----------- |
| `i_bReqLightOn` | Input | `BOOL` | | Request light on |
| `i_bReqFlashLight` | Input | `BOOL` | | Request to flash light |
| `q_bStaInput` | Output | `BOOL` | | Filtered value input (can be inverted) |
| `q_bStaInputRaw` | Output | `BOOL` | | Raw value input (can be inverted), without filtering |
| `q_bStaInputOsr` | Output | `BOOL` | | one shot rising edge value input |
| `q_bStaInputOsf` | Output | `BOOL` | | one shot falling edge value input |
| `q_bStaInputRawOsr` | Output | `BOOL` | | one shot rising edge raw value input, without filtering |
| `q_bStaInputRawOsf` | Output | `BOOL` | | one shot falling edge raw value input, without filtering |
| `m_Main` | Method | `` | | Main method of the FB |
| `p_itfConfig` | Property | `ITF_PushButtonLight_Config` | | Gets the interface to the configuration |
| `p_sInstancePath` | Property | `T_MaxString` | FB_Base |  |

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
| `s_itfConfig` | [ITF_PushButtonLight_Config](ITF_PushButtonLight_Config-%28ITF%29-GSBF_Common) | `s_fbConfig` | Configuration struct as an interface |
| `s_fbConfig` | [FB_PushButtonLight_Config](FB_PushButtonLight_Config-%28POU%29-GSBF_Common) | `` |  |
| `s_itfStatistics` | [ITF_CM_Base_Statistics](ITF_CM_Base_Statistics-%28ITF%29-GSBF_Common) | `s_fbStatistics` | Statistics |
| `s_fbStatistics` | [FB_CM_Base_Statistics](FB_CM_Base_Statistics-%28POU%29-GSBF_Common) | `` |  |
| `s_fbPushButton` | [FB_DigitalInput](FB_DigitalInput-%28POU%29-GSBF_Common) | `` | Input Pushbutton |
| `s_fbLight` | [FB_Light](FB_Light-%28POU%29-GSBF_Common) | `` | Output light |

## Methods

| Name | Returns |
| ---- | ------- |
| `_m_InitInterfaces` | `BOOL` |
| `_m_Inputs` | `` |
| `m_Main` | `` |

## Properties

| Name | Type |
| ---- | ---- |
| `p_itfConfig` | `ITF_PushButtonLight_Config` |
