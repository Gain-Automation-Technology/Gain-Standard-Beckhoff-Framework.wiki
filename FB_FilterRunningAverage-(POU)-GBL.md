[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/Filters/FB_FilterRunningAverage.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/Filters/FB_FilterRunningAverage.TcPOU)

# FB_FilterRunningAverage (FUNCTION_BLOCK)

## Description

Filter the value by as running average. See [Wikipedia](https://en.wikipedia.org/wiki/Moving_average) for more information

## Declaration

```st
(* Filter the value by as running average. See [Wikipedia](https://en.wikipedia.org/wiki/Moving_average) for more information *)
FUNCTION_BLOCK FB_FilterRunningAverage
VAR_INPUT
	i_fValue		: LREAL;	// Unfiltered input value
	i_tmFilterTime	: TIME;		// Filtertime in ms 
END_VAR
VAR_OUTPUT
	q_fValueFiltered		: LREAL;	// Filtered output value
END_VAR
VAR
	s_fFilterFactor			: LREAL;	// filter factor
	s_fCalcValueF			: LREAL;	// filtered value while calculating	
END_VAR
```

## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_fValue` | `LREAL` | `` | Unfiltered input value |
| `i_tmFilterTime` | `TIME` | `` | Filtertime in ms |

## Outputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `q_fValueFiltered` | `LREAL` | `` | Filtered output value |

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_fFilterFactor` | `LREAL` | `` | filter factor |
| `s_fCalcValueF` | `LREAL` | `` | filtered value while calculating |
