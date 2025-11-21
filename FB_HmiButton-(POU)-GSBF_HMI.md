[Home](Home) · [POUs](POUs) · [GSBF_HMI](GSBF_HMI-library)

# FB_HmiButton (FUNCTION_BLOCK)

Source: [GSBF_HMI/POUs/5_Auxiliary/HMI/Hmi_Button/FB_HmiButton.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_HMI/blob/main/GSBF_HMI/POUs/5_Auxiliary/HMI/Hmi_Button/FB_HmiButton.TcPOU)

## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
| ---- | ---- | -------- | -------------- | ----------- |
| `i_bEnable` | Input | `BOOL` | | enable the operation of the button |
| `i_bProcessState` | Input | `BOOL` | | Process state of the button	(i.e. feedback contact) |
| `i_bInvisible` | Input | `BOOL` | | make the button invisible on the HMI |
| `i_eCfgButtonType` | Input | `E_Hmi_ButtonType` | | configuration of the button: PUSHBUTTON or TOGGLEBUTTON |
| `q_bState` | Output | `BOOL` | | The actual status of the button: TRUE = pressed down |
| `q_bStateOsr` | Output | `BOOL` | | Rising edge of the button state |
| `q_bStateOsf` | Output | `BOOL` | | Falling edge of the button state |
| `m_Main` | Method | `` | | Main method of the FB |
| `m_Reset` | Method | `` | | Reset state |
| `m_Set` | Method | `` | | Method to set the state of the button to TRUE, out from the software. |

## Description

This FunctionBlock is used to control HMI Buttons.
This FB allows to enable the Button, monitor the process state of the button, make the Button invisible and determine the button type. 
As output, the FB gives the status of the button, as well as the rising and falling edge of the button state.

## Declaration

```st
(* This FunctionBlock is used to control HMI Buttons.
This FB allows to enable the Button, monitor the process state of the button, make the Button invisible and determine the button type. 
As output, the FB gives the status of the button, as well as the rising and falling edge of the button state. *)
FUNCTION_BLOCK FB_HmiButton EXTENDS FB_Base
VAR_INPUT
	i_bEnable				:	BOOL:= TRUE;	// enable the operation of the button	
	i_bProcessState			:	BOOL;			// Process state of the button	(i.e. feedback contact)					
	i_bInvisible			:	BOOL:= FALSE;	// make the button invisible on the HMI
	i_eCfgButtonType		:	E_Hmi_ButtonType := E_Hmi_ButtonType.PushButton; 	// configuration of the button: PUSHBUTTON or TOGGLEBUTTON
END_VAR
VAR_OUTPUT
	q_bState				:	BOOL;	// The actual status of the button: TRUE = pressed down							
	q_bStateOsr				:	BOOL;	// Rising edge of the button state
	q_bStateOsf				:	BOOL;	// Falling edge of the button state
END_VAR

VAR
	s_stHmi					:	ST_Hmi_Button;			// With HMI
	
	s_bState				:	BOOL;
	s_bStateOsr				:	BOOL;
	s_bStateOsf				:	BOOL;	
	s_bStatePrev			:	BOOL;

	s_bStaButtonDown		:	BOOL;
	s_bStaButtonDownOsr		:	BOOL;
	s_bStaButtonDownOsf		:	BOOL;	
	s_bStaButtonDownPrev	:	BOOL;
	
	s_nClickCounter			:	ULINT;
END_VAR
```

## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_bEnable` | `BOOL` | `TRUE` | enable the operation of the button |
| `i_bProcessState` | `BOOL` | `` | Process state of the button	(i.e. feedback contact) |
| `i_bInvisible` | `BOOL` | `FALSE` | make the button invisible on the HMI |
| `i_eCfgButtonType` | [E_Hmi_ButtonType](E_Hmi_ButtonType-%28DUT%29-GSBF_HMI) | `E_Hmi_ButtonType.PushButton` | configuration of the button: PUSHBUTTON or TOGGLEBUTTON |

## Outputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `q_bState` | `BOOL` | `` | The actual status of the button: TRUE = pressed down |
| `q_bStateOsr` | `BOOL` | `` | Rising edge of the button state |
| `q_bStateOsf` | `BOOL` | `` | Falling edge of the button state |

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_stHmi` | [ST_Hmi_Button](ST_Hmi_Button-%28DUT%29-GSBF_HMI) | `` | With HMI |
| `s_bState` | `BOOL` | `` |  |
| `s_bStateOsr` | `BOOL` | `` |  |
| `s_bStateOsf` | `BOOL` | `` |  |
| `s_bStatePrev` | `BOOL` | `` |  |
| `s_bStaButtonDown` | `BOOL` | `` |  |
| `s_bStaButtonDownOsr` | `BOOL` | `` |  |
| `s_bStaButtonDownOsf` | `BOOL` | `` |  |
| `s_bStaButtonDownPrev` | `BOOL` | `` |  |
| `s_nClickCounter` | `ULINT` | `` |  |

## Methods

| Name | Returns |
| ---- | ------- |
| `m_Main` | `` |
| `m_Reset` | `` |
| `m_Set` | `` |
