[Home](Home) · [POUs](POUs) · [GBL_HMI](GBL_HMI-library)

Source: [GBL_HMI/POUs/4_Control_Modules/HMI_CM_MotorDol_AF/HMI_CM_MotorDol_AF_Gain.TcPOU](https://github.com/Gain-Automation-Technology/GBL_HMI/blob/main/GBL_HMI/POUs/4_Control_Modules/HMI_CM_MotorDol_AF/HMI_CM_MotorDol_AF_Gain.TcPOU)

# HMI_CM_MotorDol_AF_Gain (FUNCTION_BLOCK)

## Declaration

```st
FUNCTION_BLOCK HMI_CM_MotorDol_AF_Gain EXTENDS HMI_CM_MotorDol_Gain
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
| `s_fbBtnMoveToPos` | `FB_HmiButton` | `` | HMI button move to position |
| `s_stHmiParametersAF` | [ST_HMI_CM_MotorDol_AF_Parameters](ST_HMI_CM_MotorDol_AF_Parameters-%28DUT%29-GBL_HMI) | `` | HMI parameters analog position feedback |
| `s_stHmiValuesAF` | `ST_HMI_CM_motorDol_AF_Values` | `` | HMI values analog position feedback |

## Methods

| Name | Returns |
| ---- | ------- |
| `m_HmiControl` | `` |
| `m_HmiUpdateStates` | `` |
