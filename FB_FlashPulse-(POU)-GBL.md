[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/Timers/FB_FlashPulse.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/Timers/FB_FlashPulse.TcPOU)

# FB_FlashPulse (FUNCTION_BLOCK)

## Description

Function to create a pulse with an adjustable time ON and OFF.

## Declaration

```st
(* Function to create a pulse with an adjustable time ON and OFF. *)
FUNCTION_BLOCK FB_FlashPulse EXTENDS FB_Base
VAR_INPUT
	i_bEnable: 			BOOL;	// Enable
	i_tmON: 			TIME;	// Time Q = TRUE 
	i_tmOFF: 			TIME;	// Time Q = FALSE 
END_VAR
VAR_OUTPUT
	q_bStaActive: 		BOOL;	// Output pulse on.
	q_bStaActiveOsr: 	BOOL;	// One shot rising at pulse on.

END_VAR
VAR
	s_tonOn: 			TON;
	s_tonOff: 			TON;
END_VAR
```

## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_bEnable` | `BOOL` | `` | Enable |
| `i_tmON` | `TIME` | `` | Time Q = TRUE |
| `i_tmOFF` | `TIME` | `` | Time Q = FALSE |

## Outputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `q_bStaActive` | `BOOL` | `` | Output pulse on. |
| `q_bStaActiveOsr` | `BOOL` | `` | One shot rising at pulse on. |

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_tonOn` | `TON` | `` |  |
| `s_tonOff` | `TON` | `` |  |

## Methods

| Name | Returns |
| ---- | ------- |
| `m_Main` | `` |
