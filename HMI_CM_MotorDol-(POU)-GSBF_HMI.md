[Home](Home) · [POUs](POUs) · [GSBF_HMI](GSBF_HMI-library)

# HMI_CM_MotorDol (FUNCTION_BLOCK)

Source: [GSBF_HMI/POUs/4_Control_Modules/HMI_CM_MotorDol/HMI_CM_MotorDol.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_HMI/blob/main/GSBF_HMI/POUs/4_Control_Modules/HMI_CM_MotorDol/HMI_CM_MotorDol.TcPOU)

## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
| ---- | ---- | -------- | -------------- | ----------- |
| `m_HmiControl` | Method | `` | | Hmi control |
| `m_HmiUpdateStates` | Method | `` | | Hmi update states |

## Description

This function is used to send HMI requests from the HMI to CM_MotorDol (located in GBL)

## Declaration

```st
(* This function is used to send HMI requests from the HMI to CM_MotorDol (located in GBL)
*)
FUNCTION_BLOCK HMI_CM_MotorDol EXTENDS FB_HMI_Base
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
END_VAR
```

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_itfCM_MotorDol` | `ITF_CM_MotorDol` | `` | Upgraded Interface from Control module |
| `s_fbBtnStartFwd` | [FB_HmiButton](FB_HmiButton-%28POU%29-GSBF_HMI) | `` | HMI button to start the motor in forward direction. |
| `s_fbBtnStartRev` | [FB_HmiButton](FB_HmiButton-%28POU%29-GSBF_HMI) | `` | HMI button to start the motor in reverse direction. |
| `s_fbBtnStop` | [FB_HmiButton](FB_HmiButton-%28POU%29-GSBF_HMI) | `` | HMI button to stop the motor |
| `s_fbBtnStatisticsReset` | [FB_HmiButton](FB_HmiButton-%28POU%29-GSBF_HMI) | `` | HMI button to reset all statistic data |
| `s_fbLedRun` | [FB_HmiLed](FB_HmiLed-%28POU%29-GSBF_HMI) | `` | HMI Led run |

## Methods

| Name | Returns |
| ---- | ------- |
| `m_HmiControl` | `` |
| `m_HmiUpdateStates` | `` |
