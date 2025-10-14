[Home](Home) · [POUs](POUs) · [GBL_HMI](GBL_HMI-library)

Source: [GBL_HMI/POUs/1_Management_Layer/MachineControlsManagement/FB_HMI_MachineControlsManager_StartStopMode.TcPOU](https://github.com/Gain-Automation-Technology/GBL_HMI/blob/main/GBL_HMI/POUs/1_Management_Layer/MachineControlsManagement/FB_HMI_MachineControlsManager_StartStopMode.TcPOU)

# FB_HMI_MachineControlsManager_StartStopMode (FUNCTION_BLOCK)

## Description

HMI project base. 
With the following base functionality:
	- Start button
	- Stop button
	- Reset button
	- Mode production button
	- Mode manual button

## Declaration

```st
(* 

HMI project base. 
With the following base functionality:
	- Start button
	- Stop button
	- Reset button
	- Mode production button
	- Mode manual button
	
*)


FUNCTION_BLOCK FB_HMI_MachineControlsManager_StartStopMode EXTENDS FB_HMI_Base
VAR_INPUT
END_VAR
VAR_OUTPUT
	q_bReqReset : BOOL;
END_VAR
VAR
	s_itfUnMachine			: ITF_MachineControlsManager; 			// Upgraded Interface

	s_fbBtnReqStart			: FB_HmiButton;
	s_fbBtnReqStop			: FB_HmiButton;
	s_fbBtnReqReset			: FB_HmiButton;
	
	s_fbBtnReqManual		: FB_HmiButton;
	s_fbBtnReqProduction	: FB_HmiButton;

END_VAR
```

## Outputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `q_bReqReset` | `BOOL` | `` |  |

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_itfUnMachine` | `ITF_MachineControlsManager` | `` | Upgraded Interface |
| `s_fbBtnReqStart` | `FB_HmiButton` | `` |  |
| `s_fbBtnReqStop` | `FB_HmiButton` | `` |  |
| `s_fbBtnReqReset` | `FB_HmiButton` | `` |  |
| `s_fbBtnReqManual` | `FB_HmiButton` | `` |  |
| `s_fbBtnReqProduction` | `FB_HmiButton` | `` |  |

## Methods

| Name | Returns |
| ---- | ------- |
| `m_HmiControl` | `` |
