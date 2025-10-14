[Home](Home) · [POUs](POUs) · [GBL_HMI](GBL_HMI-library)

Source: [GBL_HMI/POUs/5_Auxiliary/HMI/Hmi_Led/FB_HmiLed.TcPOU](https://github.com/Gain-Automation-Technology/GBL_HMI/blob/main/GBL_HMI/POUs/5_Auxiliary/HMI/Hmi_Led/FB_HmiLed.TcPOU)

# FB_HmiLed (FUNCTION_BLOCK)

## Description

This FunctionBlock is used to control HMI LEDs.
This FB allows to enable the LED, make the LED invisible and determine the color of the LED.

## Declaration

```st
(* This FunctionBlock is used to control HMI LEDs.
This FB allows to enable the LED, make the LED invisible and determine the color of the LED.*)
FUNCTION_BLOCK FB_HmiLed EXTENDS FB_Base
VAR_INPUT
	i_bEnable			:	BOOL:= TRUE;	// enable the state of the LED	(grayed-out)
	i_bInvisible		:	BOOL;			// make the led invisible on the HMI.
	i_eLedColor			:	E_Hmi_Color;	// Color to be displayed on the HMI
END_VAR
VAR
	s_stHmi				:	ST_Hmi_Led;		// With HMI
END_VAR
```

## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_bEnable` | `BOOL` | `TRUE` | enable the state of the LED	(grayed-out) |
| `i_bInvisible` | `BOOL` | `` | make the led invisible on the HMI. |
| `i_eLedColor` | [E_Hmi_Color](E_Hmi_Color-%28DUT%29-GBL_HMI) | `` | Color to be displayed on the HMI |

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_stHmi` | [ST_Hmi_Led](ST_Hmi_Led-%28DUT%29-GBL_HMI) | `` | With HMI |

## Methods

| Name | Returns |
| ---- | ------- |
| `m_Main` | `` |
