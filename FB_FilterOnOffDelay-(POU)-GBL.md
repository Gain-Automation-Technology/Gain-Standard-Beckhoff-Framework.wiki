[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/Filters/FB_FilterOnOffDelay.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/Filters/FB_FilterOnOffDelay.TcPOU)

# FB_FilterOnOffDelay (FUNCTION_BLOCK)

## Description

Filter the value with an on and off delay time

## Declaration

```st
(* Filter the value with an on and off delay time *)
FUNCTION_BLOCK FB_FilterOnOffDelay
VAR_INPUT
	i_bValue			: BOOL;		// Unfiltered input value
	i_tmOnDelay			: TIME;		// Delay time on
	i_tmOffDelay		: TIME;		// Delay time off
END_VAR
VAR_OUTPUT
	q_bValueFiltered	: BOOL;		// Filtered output value
END_VAR
VAR
	s_tonOndelay		: TON;		// on delay filter timer 
	s_tofOffDelay		: TOF;		// off delay filter timer
END_VAR
```

## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_bValue` | `BOOL` | `` | Unfiltered input value |
| `i_tmOnDelay` | `TIME` | `` | Delay time on |
| `i_tmOffDelay` | `TIME` | `` | Delay time off |

## Outputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `q_bValueFiltered` | `BOOL` | `` | Filtered output value |

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_tonOndelay` | `TON` | `` | on delay filter timer |
| `s_tofOffDelay` | `TOF` | `` | off delay filter timer |
