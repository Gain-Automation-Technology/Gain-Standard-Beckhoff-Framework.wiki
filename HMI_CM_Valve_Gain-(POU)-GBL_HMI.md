[Home](Home) · [POUs](POUs) · [GBL_HMI](GBL_HMI-library)

Source: [GBL_HMI/POUs/4_Control_Modules/HMI_CM_Valve/HMI_CM_Valve_Gain.TcPOU](https://github.com/Gain-Automation-Technology/GBL_HMI/blob/main/GBL_HMI/POUs/4_Control_Modules/HMI_CM_Valve/HMI_CM_Valve_Gain.TcPOU)

# HMI_CM_Valve_Gain (FUNCTION_BLOCK)

## Declaration

```st
FUNCTION_BLOCK HMI_CM_Valve_Gain EXTENDS FB_HMI_Base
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
	// Hmi Alarms
	s_fbAlarmHandlersHmi	: ARRAY[1..c_nMaxHandlersPerCollector] OF FB_AlarmHandler_HmiGain;
END_VAR
```

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_itfCM_Valve` | `ITF_CM_Valve` | `` | Upgraded Interface from Control module |
| `s_fbBtnOn` | `FB_HmiButton` | `` | HMI button ON |
| `s_fbBtnOff` | `FB_HmiButton` | `` | HMI button OFF |
| `s_fbLedOn` | `FB_HmiLed` | `` | HMI Led ON |
| `s_fbLedOff` | `FB_HmiLed` | `` | HMI Led OFF |
| `s_fbAlarmHandlersHmi` | `ARRAY[1..c_nMaxHandlersPerCollector] OF FB_AlarmHandler_HmiGain` | `` |  |

## Methods

| Name | Returns |
| ---- | ------- |
| `m_HmiControl` | `` |
| `m_HmiUpdateStates` | `` |
