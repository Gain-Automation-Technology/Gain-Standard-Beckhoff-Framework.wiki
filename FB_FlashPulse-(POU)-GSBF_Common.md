[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

# FB_FlashPulse (FUNCTION_BLOCK)

Source: [GSBF_Common/POUs/5_Auxiliary/Timers/FB_FlashPulse.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/Timers/FB_FlashPulse.TcPOU)

## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
| ---- | ---- | -------- | -------------- | ----------- |
| `i_bEnable` | Input | `BOOL` | | Enable |
| `i_tmON` | Input | `TIME` | | Time Q = TRUE |
| `i_tmOFF` | Input | `TIME` | | Time Q = FALSE |
| `q_bStaActive` | Output | `BOOL` | | Output pulse on. |
| `q_bStaActiveOsr` | Output | `BOOL` | | One shot rising at pulse on. |
| `m_Main` | Method | `` | | Main method of the FB |
| `p_sInstancePath` | Property | `T_MaxString` | FB_Base |  |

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
