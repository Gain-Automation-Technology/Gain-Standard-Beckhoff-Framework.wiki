[Home](Home) · [POUs](POUs) · [GSBF_HMI](GSBF_HMI-library)

# FB_HMI_MachineControlsManager_StartStopMode (FUNCTION_BLOCK)

Source: [GSBF_HMI/POUs/1_Management_Layer/MachineControlsManagement/FB_HMI_MachineControlsManager_StartStopMode.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_HMI/blob/main/GSBF_HMI/POUs/1_Management_Layer/MachineControlsManagement/FB_HMI_MachineControlsManager_StartStopMode.TcPOU)

## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
| ---- | ---- | -------- | -------------- | ----------- |
| `q_bReqReset` | Output | `BOOL` | |  |
| `m_HmiControl` | Method | `` | | Process inputs from HMI (e.g., buttons). If applicable, apply limitations and conversion to local variables. |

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
| `s_fbBtnReqStart` | [FB_HmiButton](FB_HmiButton-%28POU%29-GSBF_HMI) | `` |  |
| `s_fbBtnReqStop` | [FB_HmiButton](FB_HmiButton-%28POU%29-GSBF_HMI) | `` |  |
| `s_fbBtnReqReset` | [FB_HmiButton](FB_HmiButton-%28POU%29-GSBF_HMI) | `` |  |
| `s_fbBtnReqManual` | [FB_HmiButton](FB_HmiButton-%28POU%29-GSBF_HMI) | `` |  |
| `s_fbBtnReqProduction` | [FB_HmiButton](FB_HmiButton-%28POU%29-GSBF_HMI) | `` |  |

## Methods

| Name | Returns |
| ---- | ------- |
| `m_HmiControl` | `` |
