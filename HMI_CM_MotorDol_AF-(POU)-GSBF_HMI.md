[Home](Home) · [POUs](POUs) · [GSBF_HMI](GSBF_HMI-library)

# HMI_CM_MotorDol_AF (FUNCTION_BLOCK)

Source: [GSBF_HMI/POUs/4_Control_Modules/HMI_CM_MotorDol_AF/HMI_CM_MotorDol_AF.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_HMI/blob/main/GSBF_HMI/POUs/4_Control_Modules/HMI_CM_MotorDol_AF/HMI_CM_MotorDol_AF.TcPOU)

## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
| ---- | ---- | -------- | -------------- | ----------- |
| `m_HmiControl` | Method | `` | | Hmi control |
| `m_HmiUpdateStates` | Method | `` | | Hmi update states |

## Declaration

```st
FUNCTION_BLOCK HMI_CM_MotorDol_AF EXTENDS HMI_CM_MotorDol
VAR_INPUT
END_VAR
VAR_OUTPUT
END_VAR
VAR
	s_itfCM_MotorDol_AF		: ITF_CM_MotorDol_AF; 
// Hmi objects 
	// Hmi buttons
	s_fbBtnMoveToPos		: FB_HmiButton;		// HMI button move to position
	// Hmi leds
	//n.a.
	// Hmi parameters
	s_stHmiParametersAF		: ST_HMI_CM_MotorDol_AF_Parameters;		// HMI parameters analog position feedback
	// Hmi values
	s_stHmiValuesAF			: ST_HMI_CM_motorDol_AF_Values;		// HMI values analog position feedback
	// Hmi Alarms
	//available at base
END_VAR
```

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_itfCM_MotorDol_AF` | `ITF_CM_MotorDol_AF` | `` |  |
| `s_fbBtnMoveToPos` | [FB_HmiButton](FB_HmiButton-%28POU%29-GSBF_HMI) | `` | HMI button move to position |
| `s_stHmiParametersAF` | [ST_HMI_CM_MotorDol_AF_Parameters](ST_HMI_CM_MotorDol_AF_Parameters-%28DUT%29-GSBF_HMI) | `` | HMI parameters analog position feedback |
| `s_stHmiValuesAF` | `ST_HMI_CM_motorDol_AF_Values` | `` | HMI values analog position feedback |

## Methods

| Name | Returns |
| ---- | ------- |
| `m_HmiControl` | `` |
| `m_HmiUpdateStates` | `` |
