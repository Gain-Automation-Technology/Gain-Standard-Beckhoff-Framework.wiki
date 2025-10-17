[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/1_Management_Layer/MachineControlsManagement/FB_MachineControlsManager.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/1_Management_Layer/MachineControlsManagement/FB_MachineControlsManager.TcPOU)

# FB_MachineControlsManager (FUNCTION_BLOCK)

## Description

Machine controls manager with buttons, light and sound 
Available buttons
- Start
- Stop
Available lights:
- Start button light
- Stop button light
- stack-light red
- stack-light orange
- stack-light blue
- stack-light green
- stack-light white
Available sounds:
- Horn
The functionality of the buttons is depending on the chossen Control Type.

## Declaration

```st
(* Machine controls manager with buttons, light and sound 
Available buttons
- Start
- Stop
Available lights:
- Start button light
- Stop button light
- stack-light red
- stack-light orange
- stack-light blue
- stack-light green
- stack-light white
Available sounds:
- Horn
The functionality of the buttons is depending on the chossen Control Type. *)
FUNCTION_BLOCK FB_MachineControlsManager EXTENDS FB_BaseExt IMPLEMENTS ITF_MachineControlsManager
VAR_INPUT
	i_eCfgCtrlType				: E_MachineControlsManager_Type; // Mode manage type, selection by enum E_ModeManager_Type
	i_astPackML_Status			: ARRAY[1..Param_Machine.c_nMaxNrOfUnits] OF ST_PackML_Status;
	i_nCfgNrOfUsedUnits			: INT;
	i_stStackLightPackML_Status	: ST_PackML_Status;		// PackML status to control the stack-light
	i_bStaDownStream_NotRunning	: BOOL;	// Status needed to control the stack-light
	i_bStaUpStream_NotRunning	: BOOL;	// Status needed to control the stack-light
	i_bStaLowOnMaterials		: BOOL;	// Status needed to control the stack-light
END_VAR
VAR_OUTPUT
	q_stPackML_Command	: ST_PackML_Command; 
END_VAR
VAR	
// Config
	s_itfConfig						: ITF_MachineControlsManager_Config;	// Configuration struct as an interface
	{attribute 'hide'}
	s_fbConfig						: FB_MachineControlsManager_Config; 
	
// Statistics
	s_itfStatistics					: ITF_BaseExt_Statistics;
	{attribute 'hide'}
	s_fbStatistics					: FB_BaseExt_Statistics; 
	
// From HMI via interface
	s_bReqStartFromItf				: BOOL;
	s_bReqStopFromItf				: BOOL;
	s_eReqModeFromItf				: E_PackML_Mode := E_PackML_Mode.Production;	// Request mode 
	
// Hmi connection	
	s_itfHmi						: ITF_Hmi_Base;
	
// Buttons
	s_afbDiBtnStart					: ARRAY[1..Param_Machine.c_nMachineControlsManager_NrOfStartButtons] OF FB_DigitalInput;
	s_afbDiBtnStop 					: ARRAY[1..Param_Machine.c_nMachineControlsManager_NrOfStopButtons] OF FB_DigitalInput;
	
// Digital outputs - Lights
	s_fbDoStartButtonLight			: FB_DigitalOutput; // Light in the start button
	s_fbDoStopButtonLight			: FB_DigitalOutput; // Light in the stop button

// Stack light
	s_fbStackLight					: FB_StackLights;

// Local var	
	s_bReqStart						: BOOL;
	s_bReqStop						: BOOL;
	                        		
	s_nIndex						: INT;
	                        		
	s_osrReqStart					: R_TRIG;
	s_osrReqStop					: R_TRIG;
	s_eReqModeFromHmiPrev			: E_PackML_Mode;	// Request mode 
	s_nCfgNrOfUsedUnits				: INT;
END_VAR
```

## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_eCfgCtrlType` | [E_MachineControlsManager_Type](E_MachineControlsManager_Type-%28DUT%29-GBL) | `` | Mode manage type, selection by enum E_ModeManager_Type |
| `i_astPackML_Status` | `ARRAY[1..Param_Machine.c_nMaxNrOfUnits] OF ST_PackML_Status` | `` |  |
| `i_nCfgNrOfUsedUnits` | `INT` | `` |  |
| `i_stStackLightPackML_Status` | [ST_PackML_Status](ST_PackML_Status-%28DUT%29-GBL) | `` | PackML status to control the stack-light |
| `i_bStaDownStream_NotRunning` | `BOOL` | `` | Status needed to control the stack-light |
| `i_bStaUpStream_NotRunning` | `BOOL` | `` | Status needed to control the stack-light |
| `i_bStaLowOnMaterials` | `BOOL` | `` | Status needed to control the stack-light |

## Outputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `q_stPackML_Command` | [ST_PackML_Command](ST_PackML_Command-%28DUT%29-GBL) | `` |  |

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_itfConfig` | `ITF_MachineControlsManager_Config` | `` | Configuration struct as an interface |
| `s_fbConfig` | `FB_MachineControlsManager_Config` | `` |  |
| `s_itfStatistics` | `ITF_BaseExt_Statistics` | `` | Statistics |
| `s_fbStatistics` | `FB_BaseExt_Statistics` | `` |  |
| `s_bReqStartFromItf` | `BOOL` | `` | From HMI via interface |
| `s_bReqStopFromItf` | `BOOL` | `` |  |
| `s_eReqModeFromItf` | [E_PackML_Mode](E_PackML_Mode-%28DUT%29-GBL) | `E_PackML_Mode.Production` | Request mode |
| `s_itfHmi` | `ITF_Hmi_Base` | `` | Hmi connection |
| `s_afbDiBtnStart` | `ARRAY[1..Param_Machine.c_nMachineControlsManager_NrOfStartButtons] OF FB_DigitalInput` | `` | Buttons |
| `s_afbDiBtnStop` | `ARRAY[1..Param_Machine.c_nMachineControlsManager_NrOfStopButtons] OF FB_DigitalInput` | `` |  |
| `s_fbDoStartButtonLight` | `FB_DigitalOutput` | `` | Light in the start button |
| `s_fbDoStopButtonLight` | `FB_DigitalOutput` | `` | Light in the stop button |
| `s_fbStackLight` | `FB_StackLights` | `` | Stack light |
| `s_bReqStart` | `BOOL` | `` |  |
| `s_bReqStop` | `BOOL` | `` |  |
| `s_nIndex` | `INT` | `` |  |
| `s_osrReqStart` | `R_TRIG` | `` |  |
| `s_osrReqStop` | `R_TRIG` | `` |  |
| `s_eReqModeFromHmiPrev` | [E_PackML_Mode](E_PackML_Mode-%28DUT%29-GBL) | `` | Request mode |
| `s_nCfgNrOfUsedUnits` | `INT` | `` |  |

## Methods

| Name | Returns |
| ---- | ------- |
| `_m_ControlByStartStop` | `BOOL` |
| `_m_ControlByStartStopMode` | `BOOL` |
| `_m_ControlUserDefined` | `BOOL` |
| `_m_InitInterfaces` | `BOOL;` |
| `_m_Inputs` | `` |
| `_m_Logic_ButtonLights` | `` |
| `_m_Logic_StackLight` | `` |
| `m_AddHmi` | `BOOL` |
| `m_Main` | `` |

## Properties

| Name | Type |
| ---- | ---- |
| `p_bReqStart` | `= 'call'}` |
| `p_bReqStop` | `= 'call'}` |
| `p_eActMode` | `= 'call'}` |
| `p_eActState` | `= 'call'}` |
| `p_eReqMode` | `= 'call'}` |
| `p_itfConfig` | `` |
