[Home](Home) · [POUs](POUs) · [GBL_HMI](GBL_HMI-library)

Source: [GBL_HMI/POUs/4_Control_Modules/HMI_CM_Servo/HMI_CM_Servo_Gain.TcPOU](https://github.com/Gain-Automation-Technology/GBL_HMI/blob/main/GBL_HMI/POUs/4_Control_Modules/HMI_CM_Servo/HMI_CM_Servo_Gain.TcPOU)

# HMI_CM_Servo_Gain (FUNCTION_BLOCK)

## Declaration

```st
FUNCTION_BLOCK HMI_CM_Servo_Gain EXTENDS FB_HMI_Base
VAR_INPUT
	i_eCfgMoveAbs			: E_HMI_CM_SERVO_MoveAbsMode_Direction := E_HMI_CM_SERVO_MoveAbsMode_Direction.MoveToModuloPosShortestWay; // Used move function to move to a requested position
END_VAR
VAR
// Servo interface
	s_itfCM_Servo			: ITF_CM_ServoBase;
	s_stAlarmStates			: ST_AlarmCollectedState;
	s_bBrakeOverrideState	: BOOL;
	s_bStaError				: BOOL;
// Hmi objects 
	// Hmi buttons
	s_fbBtnForwardFast		: FB_HmiButton;	// (++) bit 0 move large offset forward
	s_fbBtnForwardSlow		: FB_HmiButton; // ( +) bit 1 move small offset forward
	s_fbBtnReverseFast		: FB_HmiButton; // (--) bit 2 move large offset reverse
	s_fbBtnReverseSlow		: FB_HmiButton; // ( -) bit 3 move small offset reverse
	s_fbBtnStop				: FB_HmiButton; // bit 6 Stop moving to requested position
	s_fbBtnMoveToPos		: FB_HmiButton; // bit 7 Start move to requested position
	s_fbBtnBrakeToggle		: FB_HmiButton; // bit 8 Brake control, toggle brake
	s_fbBtnReferenceStart	: FB_HmiButton; // bit 9 reference drive, start reference run
	// Hmi parameters
	s_stHmiParameters		: ST_HMI_CM_Servo_Parameters;
	// Hmi values
	s_stHmiValues			: ST_HMI_CM_Servo_Values;
	// Hmi Alarms
	s_fbAlarmHandlersHmi	: ARRAY[1..c_nMaxHandlersPerCollector] OF FB_AlarmHandler_HmiGain;
	
END_VAR
```

## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_eCfgMoveAbs` | `E_HMI_CM_SERVO_MoveAbsMode_Direction` | `E_HMI_CM_SERVO_MoveAbsMode_Direction.MoveToModuloPosShortestWay` | Used move function to move to a requested position |

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_itfCM_Servo` | `ITF_CM_ServoBase` | `` | Servo interface |
| `s_stAlarmStates` | `ST_AlarmCollectedState` | `` |  |
| `s_bBrakeOverrideState` | `BOOL` | `` |  |
| `s_bStaError` | `BOOL` | `` |  |
| `s_fbBtnForwardFast` | `FB_HmiButton` | `` | (++) bit 0 move large offset forward |
| `s_fbBtnForwardSlow` | `FB_HmiButton` | `` | ( +) bit 1 move small offset forward |
| `s_fbBtnReverseFast` | `FB_HmiButton` | `` | (--) bit 2 move large offset reverse |
| `s_fbBtnReverseSlow` | `FB_HmiButton` | `` | ( -) bit 3 move small offset reverse |
| `s_fbBtnStop` | `FB_HmiButton` | `` | bit 6 Stop moving to requested position |
| `s_fbBtnMoveToPos` | `FB_HmiButton` | `` | bit 7 Start move to requested position |
| `s_fbBtnBrakeToggle` | `FB_HmiButton` | `` | bit 8 Brake control, toggle brake |
| `s_fbBtnReferenceStart` | `FB_HmiButton` | `` | bit 9 reference drive, start reference run |
| `s_stHmiParameters` | [ST_HMI_CM_Servo_Parameters](ST_HMI_CM_Servo_Parameters-%28DUT%29-GBL_HMI) | `` | Hmi parameters |
| `s_stHmiValues` | [ST_HMI_CM_Servo_Values](ST_HMI_CM_Servo_Values-%28DUT%29-GBL_HMI) | `` | Hmi values |
| `s_fbAlarmHandlersHmi` | `ARRAY[1..c_nMaxHandlersPerCollector] OF FB_AlarmHandler_HmiGain` | `` |  |

## Methods

| Name | Returns |
| ---- | ------- |
| `_m_HmiControl` | `` |
| `m_HmiUpdateStates` | `` |
