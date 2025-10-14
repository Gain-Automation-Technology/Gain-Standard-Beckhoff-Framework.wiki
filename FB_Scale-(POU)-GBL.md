[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/Filters/FB_Scale.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/Filters/FB_Scale.TcPOU)

# FB_Scale (FUNCTION_BLOCK)

## Description

The FunctionBlock FB_Scale is used to  linear scale a raw value to a scaled value.
The min/max value of the raw and scaled value is used for calculating the scale factor.
This scale factor is then used to calculate the output value.

## Declaration

```st
(* The FunctionBlock FB_Scale is used to  linear scale a raw value to a scaled value.
The min/max value of the raw and scaled value is used for calculating the scale factor.
This scale factor is then used to calculate the output value.
*)
FUNCTION_BLOCK FB_Scale EXTENDS FB_Base
VAR_INPUT
	i_fRawValue				: LREAL;	// Raw/Un-scaled value of analogue input in engineering units
	i_fRawMinValue			: LREAL;	// Min value of input
	i_fRawMaxValue			: LREAL;	// Max value of input
	i_fScaledMinValue		: LREAL;	// Min value of output
	i_fScaledMaxValue		: LREAL;	// Max value of output
	i_bCfgLimitValToMinMax	: BOOL := TRUE; // Limit the scaled value to the min max scaled value
END_VAR
VAR_OUTPUT
	q_fOutputValue		: LREAL;	// Scaled value output 
END_VAR
VAR
	// local 
	s_fScaleFactor	: LREAL;
END_VAR
```

## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_fRawValue` | `LREAL` | `` | Raw/Un-scaled value of analogue input in engineering units |
| `i_fRawMinValue` | `LREAL` | `` | Min value of input |
| `i_fRawMaxValue` | `LREAL` | `` | Max value of input |
| `i_fScaledMinValue` | `LREAL` | `` | Min value of output |
| `i_fScaledMaxValue` | `LREAL` | `` | Max value of output |
| `i_bCfgLimitValToMinMax` | `BOOL` | `TRUE` | Limit the scaled value to the min max scaled value |

## Outputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `q_fOutputValue` | `LREAL` | `` | Scaled value output |

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_fScaleFactor` | `LREAL` | `` | local |

## Methods

| Name | Returns |
| ---- | ------- |
| `m_Main` | `` |
