[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/1_Management_Layer/AlarmManagement/AlarmManager/FB_AlarmManager.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/1_Management_Layer/AlarmManagement/AlarmManager/FB_AlarmManager.TcPOU)

# FB_AlarmManager (FUNCTION_BLOCK)

## Description

Function to handles the reset buttons from Hardware, HMI, etc. and make this available to the Units. Also it control the button light in the reset button.

## Declaration

```st
(*Function to handles the reset buttons from Hardware, HMI, etc. and make this available to the Units. Also it control the button light in the reset button.
*)
{attribute 'reflection'} 
FUNCTION_BLOCK FB_AlarmManager EXTENDS FB_Base IMPLEMENTS ITF_AlarmCollector_Connector
VAR_INPUT
	i_bCmdResetFromHmi			: BOOL; // Input from HMI function for alarm reset command.
	i_bStaResettableAlarmActive	: BOOL;	// Input from highest alarm collectors that a resettable alarm is active.
END_VAR
VAR_OUTPUT
	q_bCmdReset				: BOOL;
	q_astList				: ARRAY[1..Param_Alarms.c_nMaxNrOfListEntries] OF ST_AlarmManager_ListEntry;
END_VAR
VAR
// Config Struct
	s_stConfig			: ST_AlarmManager_Config;
	
// Buttons
	// Reset buttons 
	s_fbDiBtnReset		: ARRAY[1..Param_Alarms.c_nAlarmManager_MaxNrOfResetBtn] OF FB_DigitalInput;		// Reset buttons
	
// Lights
	s_fbDoResetLight	: ARRAY[1..Param_Alarms.c_nAlarmManager_MaxNrOfResetBtn] OF FB_DigitalOutput; // Light in reset button

// Local var
	s_nIndex				: INT;
	s_bCmdResetFromDebug	: BOOL;
	s_bCmdResetFromHW		: BOOL;
	s_tpResetPulse			: TP;
	// Alarm list
	s_nIndexList			: UINT;
	s_astList_Build			: ARRAY[1..Param_Alarms.c_nMaxNrOfListEntries] OF ST_AlarmManager_ListEntry;
	
	s_fbAlmProgramErrorActive : FB_AlarmHandler;
	s_stAlmProgramErrorActive : ST_AlarmHandler_Config := (nIDnr := 1, stEventEntry := TC_EVENTS.ec_GBL_Alarms.FB_AlarmManager_AlmProgramErrorActive);	// Alarmhandler for Thermal contacts

END_VAR
```

## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_bCmdResetFromHmi` | `BOOL` | `` | Input from HMI function for alarm reset command. |
| `i_bStaResettableAlarmActive` | `BOOL` | `` | Input from highest alarm collectors that a resettable alarm is active. |

## Outputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `q_bCmdReset` | `BOOL` | `` |  |
| `q_astList` | `ARRAY[1..Param_Alarms.c_nMaxNrOfListEntries] OF ST_AlarmManager_ListEntry` | `` |  |

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_stConfig` | [ST_AlarmManager_Config](ST_AlarmManager_Config-%28DUT%29-GBL) | `` | Config Struct |
| `s_fbDiBtnReset` | `ARRAY[1..Param_Alarms.c_nAlarmManager_MaxNrOfResetBtn] OF FB_DigitalInput` | `` | Reset buttons |
| `s_fbDoResetLight` | `ARRAY[1..Param_Alarms.c_nAlarmManager_MaxNrOfResetBtn] OF FB_DigitalOutput` | `` | Light in reset button |
| `s_nIndex` | `INT` | `` |  |
| `s_bCmdResetFromDebug` | `BOOL` | `` |  |
| `s_bCmdResetFromHW` | `BOOL` | `` |  |
| `s_tpResetPulse` | `TP` | `` |  |
| `s_nIndexList` | `UINT` | `` | Alarm list |
| `s_astList_Build` | `ARRAY[1..Param_Alarms.c_nMaxNrOfListEntries] OF ST_AlarmManager_ListEntry` | `` |  |
| `s_fbAlmProgramErrorActive` | `FB_AlarmHandler` | `` |  |
| `s_stAlmProgramErrorActive` | [ST_AlarmHandler_Config](ST_AlarmHandler_Config-%28DUT%29-GBL) | `(nIDnr := 1, stEventEntry := TC_EVENTS.ec_GBL_Alarms.FB_AlarmManager_AlmProgramErrorActive)` | Alarmhandler for Thermal contacts |

## Methods

| Name | Returns |
| ---- | ------- |
| `_m_AddAlarmToList` | `BOOL` |
| `_m_Inputs` | `` |
| `_m_Logic_ResetButtons` | `` |
| `_m_Logic_ResetLight` | `` |
| `_m_Outputs` | `` |
| `m_AddAlarmCollector` | `BOOL` |
| `m_AddAlarmHandler` | `BOOL` |
| `m_Main` | `` |
| `m_UpdateStateByAlarmHandler` | `BOOL` |
| `m_UpdateStateByChildAlarmCollector` | `BOOL` |

## Properties

| Name | Type |
| ---- | ---- |
| `p_bStaDisabled` | `` |
| `p_rstConfig` | `REFERENCE TO ST_AlarmManager_Config` |
