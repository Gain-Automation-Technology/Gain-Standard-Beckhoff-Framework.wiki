[Home](Home) · [POUs](POUs) · [GBL_HMI](GBL_HMI-library)

Source: [GBL_HMI/POUs/4_Control_Modules/HMI_CM_MotorDol/HMI_CM_MotorDol_Gain.TcPOU](https://github.com/Gain-Automation-Technology/GBL_HMI/blob/main/GBL_HMI/POUs/4_Control_Modules/HMI_CM_MotorDol/HMI_CM_MotorDol_Gain.TcPOU)

# HMI_CM_MotorDol_Gain (FUNCTION_BLOCK)

## Description

This function is used to send HMI requests from the HMI to CM_MotorDol (located in GBL)

## Declaration

```st
(* This function is used to send HMI requests from the HMI to CM_MotorDol (located in GBL)
*)
FUNCTION_BLOCK HMI_CM_MotorDol_Gain EXTENDS FB_HMI_Base
VAR_INPUT
END_VAR
VAR_OUTPUT
END_VAR
VAR
	s_itfCM_MotorDol		: ITF_CM_MotorDol; // Upgraded Interface from Control module
// Hmi objects 
	// Hmi buttons
	s_fbBtnStartFwd			: FB_HmiButton;		// HMI button to start the motor in forward direction.
	s_fbBtnStartRev			: FB_HmiButton;		// HMI button to start the motor in reverse direction.
	s_fbBtnStop				: FB_HmiButton;		// HMI button to stop the motor	
	s_fbBtnStatisticsReset	: FB_HmiButton;		// HMI button to reset all statistic data	
	// Hmi leds
	s_fbLedRun				: FB_HmiLed;		// HMI Led run
	// Hmi Alarms
	s_fbAlarmHandlersHmi	: ARRAY[1..c_nMaxHandlersPerCollector] OF FB_AlarmHandler_HmiGain;		// HMI Alarm handlers
END_VAR
```

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_itfCM_MotorDol` | `ITF_CM_MotorDol` | `` | Upgraded Interface from Control module |
| `s_fbBtnStartFwd` | `FB_HmiButton` | `` | HMI button to start the motor in forward direction. |
| `s_fbBtnStartRev` | `FB_HmiButton` | `` | HMI button to start the motor in reverse direction. |
| `s_fbBtnStop` | `FB_HmiButton` | `` | HMI button to stop the motor |
| `s_fbBtnStatisticsReset` | `FB_HmiButton` | `` | HMI button to reset all statistic data |
| `s_fbLedRun` | `FB_HmiLed` | `` | HMI Led run |
| `s_fbAlarmHandlersHmi` | `ARRAY[1..c_nMaxHandlersPerCollector] OF FB_AlarmHandler_HmiGain` | `` | HMI Alarm handlers |

## Methods

| Name | Returns |
| ---- | ------- |
| `m_HmiControl` | `` |
| `m_HmiUpdateStates` | `` |
