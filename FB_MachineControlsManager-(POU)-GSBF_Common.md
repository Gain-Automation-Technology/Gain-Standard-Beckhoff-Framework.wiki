[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

# FB_MachineControlsManager (FUNCTION_BLOCK)

Source: [GSBF_Common/POUs/1_Management_Layer/MachineControlsManagement/FB_MachineControlsManager.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/1_Management_Layer/MachineControlsManagement/FB_MachineControlsManager.TcPOU)

## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
| ---- | ---- | -------- | -------------- | ----------- |
| `i_eCfgCtrlType` | Input | `E_MachineControlsManager_Type` | | Mode manage type, selection by enum E_ModeManager_Type |
| `i_astPackML_Status` | Input | `ARRAY[1..Param_Machine.c_nMaxNrOfUnits] OF ST_PackML_Status` | |  |
| `i_nCfgNrOfUsedUnits` | Input | `INT` | |  |
| `i_stStackLightPackML_Status` | Input | `ST_PackML_Status` | | PackML status to control the stack-light |
| `i_bStaDownStream_NotRunning` | Input | `BOOL` | | Status needed to control the stack-light |
| `i_bStaUpStream_NotRunning` | Input | `BOOL` | | Status needed to control the stack-light |
| `i_bStaLowOnMaterials` | Input | `BOOL` | | Status needed to control the stack-light |
| `q_stPackML_Command` | Output | `ST_PackML_Command` | |  |
| `m_AddHmi` | Method | `BOOL` | | Method to add HMI |
| `m_Main` | Method | `` | | Main method of the Manager. |
| `p_bReqStart` | Property | `BOOL` | |  |
| `p_bReqStop` | Property | `BOOL` | |  |
| [p_eActMode](E_PackML_Mode-(DUT)-GSBF_Common) | Property | `E_PackML_Mode` | |  |
| [p_eActState](E_PackML_State-(DUT)-GSBF_Common) | Property | `E_PackML_State` | |  |
| [p_eReqMode](E_PackML_Mode-(DUT)-GSBF_Common) | Property | `E_PackML_Mode` | |  |
| `p_itfConfig` | Property | `ITF_MachineControlsManager_Config` | | Gets the interface to the configuration |
| `p_sInstancePath` | Property | `T_MaxString` | FB_Base |  |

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
| `i_eCfgCtrlType` | [E_MachineControlsManager_Type](E_MachineControlsManager_Type-%28DUT%29-GSBF_Common) | `` | Mode manage type, selection by enum E_ModeManager_Type |
| `i_astPackML_Status` | [ARRAY[1..Param_Machine.c_nMaxNrOfUnits] OF ST_PackML_Status](ST_PackML_Status-%28DUT%29-GSBF_Common) | `` |  |
| `i_nCfgNrOfUsedUnits` | `INT` | `` |  |
| `i_stStackLightPackML_Status` | [ST_PackML_Status](ST_PackML_Status-%28DUT%29-GSBF_Common) | `` | PackML status to control the stack-light |
| `i_bStaDownStream_NotRunning` | `BOOL` | `` | Status needed to control the stack-light |
| `i_bStaUpStream_NotRunning` | `BOOL` | `` | Status needed to control the stack-light |
| `i_bStaLowOnMaterials` | `BOOL` | `` | Status needed to control the stack-light |

## Outputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `q_stPackML_Command` | [ST_PackML_Command](ST_PackML_Command-%28DUT%29-GSBF_Common) | `` |  |

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_itfConfig` | [ITF_MachineControlsManager_Config](ITF_MachineControlsManager_Config-%28ITF%29-GSBF_Common) | `` | Configuration struct as an interface |
| `s_fbConfig` | [FB_MachineControlsManager_Config](FB_MachineControlsManager_Config-%28POU%29-GSBF_Common) | `` |  |
| `s_itfStatistics` | [ITF_BaseExt_Statistics](ITF_BaseExt_Statistics-%28ITF%29-GSBF_Common) | `` | Statistics |
| `s_fbStatistics` | [FB_BaseExt_Statistics](FB_BaseExt_Statistics-%28POU%29-GSBF_Common) | `` |  |
| `s_bReqStartFromItf` | `BOOL` | `` | From HMI via interface |
| `s_bReqStopFromItf` | `BOOL` | `` |  |
| `s_eReqModeFromItf` | [E_PackML_Mode](E_PackML_Mode-%28DUT%29-GSBF_Common) | `E_PackML_Mode.Production` | Request mode |
| `s_itfHmi` | [ITF_Hmi_Base](ITF_Hmi_Base-%28ITF%29-GSBF_Common) | `` | Hmi connection |
| `s_afbDiBtnStart` | [ARRAY[1..Param_Machine.c_nMachineControlsManager_NrOfStartButtons] OF FB_DigitalInput](FB_DigitalInput-%28POU%29-GSBF_Common) | `` | Buttons |
| `s_afbDiBtnStop` | [ARRAY[1..Param_Machine.c_nMachineControlsManager_NrOfStopButtons] OF FB_DigitalInput](FB_DigitalInput-%28POU%29-GSBF_Common) | `` |  |
| `s_fbDoStartButtonLight` | [FB_DigitalOutput](FB_DigitalOutput-%28POU%29-GSBF_Common) | `` | Light in the start button |
| `s_fbDoStopButtonLight` | [FB_DigitalOutput](FB_DigitalOutput-%28POU%29-GSBF_Common) | `` | Light in the stop button |
| `s_fbStackLight` | [FB_StackLights](FB_StackLights-%28POU%29-GSBF_Common) | `` | Stack light |
| `s_bReqStart` | `BOOL` | `` |  |
| `s_bReqStop` | `BOOL` | `` |  |
| `s_nIndex` | `INT` | `` |  |
| `s_osrReqStart` | `R_TRIG` | `` |  |
| `s_osrReqStop` | `R_TRIG` | `` |  |
| `s_eReqModeFromHmiPrev` | [E_PackML_Mode](E_PackML_Mode-%28DUT%29-GSBF_Common) | `` | Request mode |
| `s_nCfgNrOfUsedUnits` | `INT` | `` |  |

## Methods

| Name | Returns |
| ---- | ------- |
| `_m_ControlByStartStop` | `BOOL` |
| `_m_ControlByStartStopMode` | `BOOL` |
| `_m_ControlUserDefined` | `BOOL` |
| `_m_InitInterfaces` | `BOOL` |
| `_m_Inputs` | `` |
| `_m_Logic_ButtonLights` | `` |
| `_m_Logic_StackLight` | `` |
| `m_AddHmi` | `BOOL` |
| `m_Main` | `` |

## Properties

| Name | Type |
| ---- | ---- |
| `p_bReqStart` | `BOOL` |
| `p_bReqStop` | `BOOL` |
| `p_eActMode` | `E_PackML_Mode` |
| `p_eActState` | `E_PackML_State` |
| `p_eReqMode` | `E_PackML_Mode` |
| `p_itfConfig` | `ITF_MachineControlsManager_Config` |
