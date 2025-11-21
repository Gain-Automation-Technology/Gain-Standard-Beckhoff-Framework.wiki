[Home](Home) · [POUs](POUs) · [GSBF_HMI](GSBF_HMI-library)

# HMI_CM_Valve (FUNCTION_BLOCK)

Source: [GSBF_HMI/POUs/4_Control_Modules/HMI_CM_Valve/HMI_CM_Valve.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_HMI/blob/main/GSBF_HMI/POUs/4_Control_Modules/HMI_CM_Valve/HMI_CM_Valve.TcPOU)

## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
| ---- | ---- | -------- | -------------- | ----------- |
| `m_HmiControl` | Method | `` | | Hmi control |
| `m_HmiUpdateStates` | Method | `` | | Hmi update states |

## Declaration

```st
FUNCTION_BLOCK HMI_CM_Valve EXTENDS FB_HMI_Base
VAR_INPUT
END_VAR
VAR_OUTPUT
END_VAR
VAR
	s_itfCM_Valve			: ITF_CM_Valve; // Upgraded Interface from Control module
// Hmi objects 
	// Hmi buttons
	s_fbBtnOn				: FB_HmiButton;		// HMI button ON
	s_fbBtnOff				: FB_HmiButton;		// HMI button OFF
	// Hmi leds
	s_fbLedOn				: FB_HmiLed;		// HMI Led ON
	s_fbLedOff				: FB_HmiLed;		// HMI Led OFF
END_VAR
```

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_itfCM_Valve` | `ITF_CM_Valve` | `` | Upgraded Interface from Control module |
| `s_fbBtnOn` | [FB_HmiButton](FB_HmiButton-%28POU%29-GSBF_HMI) | `` | HMI button ON |
| `s_fbBtnOff` | [FB_HmiButton](FB_HmiButton-%28POU%29-GSBF_HMI) | `` | HMI button OFF |
| `s_fbLedOn` | [FB_HmiLed](FB_HmiLed-%28POU%29-GSBF_HMI) | `` | HMI Led ON |
| `s_fbLedOff` | [FB_HmiLed](FB_HmiLed-%28POU%29-GSBF_HMI) | `` | HMI Led OFF |

## Methods

| Name | Returns |
| ---- | ------- |
| `m_HmiControl` | `` |
| `m_HmiUpdateStates` | `` |
