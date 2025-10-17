[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/StackLight/FB_StackLights.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/StackLight/FB_StackLights.TcPOU)

# FB_StackLights (FUNCTION_BLOCK)

## Description

This function controls a signal stack of lights with horn.
Available stacklight colors are:
- Red
- Orange/Yellow/Amber
- Blue
- Green
- White

## Declaration

```st
(* This function controls a signal stack of lights with horn.
Available stacklight colors are:
- Red
- Orange/Yellow/Amber
- Blue
- Green
- White *)
FUNCTION_BLOCK FB_StackLights EXTENDS FB_BaseExt IMPLEMENTS ITF_StackLights
VAR_INPUT
	i_bCmdHornOn_Continuous				: BOOL;
	i_bCmdHornOn_Flashing				: BOOL;
	
	i_bCmdRedLightOn_Continuous			: BOOL;
	i_bCmdOrangeLightOn_Continuous		: BOOL;
	i_bCmdBlueLightOn_Continuous		: BOOL;
	i_bCmdGreenLightOn_Continuous		: BOOL;
	i_bCmdWhiteLightOn_Continuous		: BOOL;
	
	i_bCmdRedLightOn_Flashing			: BOOL;
	i_bCmdOrangeLightOn_Flashing		: BOOL;
	i_bCmdBlueLightOn_Flashing			: BOOL;
	i_bCmdGreenLightOn_Flashing			: BOOL;
	i_bCmdWhiteLightOn_Flashing			: BOOL;
END_VAR
VAR_OUTPUT
END_VAR
VAR
// Config
	s_itfConfig							: ITF_StackLight_Config;				// Configuration struct as an interface
	{attribute 'hide'}
	s_fbConfig							: FB_StackLight_Config;

// Statistics
	s_itfStatistics						: ITF_BaseExt_Statistics;
	{attribute 'hide'}
	s_fbStatistics						: FB_BaseExt_Statistics;
	
// Digital outputs
	s_fbDoHorn							: FB_DigitalOutput; 					// Horn
	s_fbDoStackLight_Red				: FB_DigitalOutput; 					// Stacklight; Red light
	s_fbDoStackLight_Orange				: FB_DigitalOutput; 					// Stacklight; Orange/Yellow/Amber light
	s_fbDoStackLight_Blue				: FB_DigitalOutput; 					// Stacklight; Blue light
	s_fbDoStackLight_Green				: FB_DigitalOutput; 					// Stacklight; Green light
	s_fbDoStackLight_White				: FB_DigitalOutput; 					// Stacklight; White light
END_VAR
```

## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_bCmdHornOn_Continuous` | `BOOL` | `` |  |
| `i_bCmdHornOn_Flashing` | `BOOL` | `` |  |
| `i_bCmdRedLightOn_Continuous` | `BOOL` | `` |  |
| `i_bCmdOrangeLightOn_Continuous` | `BOOL` | `` |  |
| `i_bCmdBlueLightOn_Continuous` | `BOOL` | `` |  |
| `i_bCmdGreenLightOn_Continuous` | `BOOL` | `` |  |
| `i_bCmdWhiteLightOn_Continuous` | `BOOL` | `` |  |
| `i_bCmdRedLightOn_Flashing` | `BOOL` | `` |  |
| `i_bCmdOrangeLightOn_Flashing` | `BOOL` | `` |  |
| `i_bCmdBlueLightOn_Flashing` | `BOOL` | `` |  |
| `i_bCmdGreenLightOn_Flashing` | `BOOL` | `` |  |
| `i_bCmdWhiteLightOn_Flashing` | `BOOL` | `` |  |

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_itfConfig` | `ITF_StackLight_Config` | `` | Configuration struct as an interface |
| `s_fbConfig` | `FB_StackLight_Config` | `` |  |
| `s_itfStatistics` | `ITF_BaseExt_Statistics` | `` | Statistics |
| `s_fbStatistics` | `FB_BaseExt_Statistics` | `` |  |
| `s_fbDoHorn` | `FB_DigitalOutput` | `` | Horn |
| `s_fbDoStackLight_Red` | `FB_DigitalOutput` | `` | Stacklight; Red light |
| `s_fbDoStackLight_Orange` | `FB_DigitalOutput` | `` | Stacklight; Orange/Yellow/Amber light |
| `s_fbDoStackLight_Blue` | `FB_DigitalOutput` | `` | Stacklight; Blue light |
| `s_fbDoStackLight_Green` | `FB_DigitalOutput` | `` | Stacklight; Green light |
| `s_fbDoStackLight_White` | `FB_DigitalOutput` | `` | Stacklight; White light |

## Methods

| Name | Returns |
| ---- | ------- |
| `_m_InitInterfaces` | `BOOL;` |
| `_m_Logic` | `` |
| `_m_Outputs` | `` |
| `m_Main` | `` |

## Properties

| Name | Type |
| ---- | ---- |
| `p_itfConfig` | `` |
