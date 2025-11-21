[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

# FB_Scale (FUNCTION_BLOCK)

Source: [GSBF_Common/POUs/5_Auxiliary/Filters/FB_Scale.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/Filters/FB_Scale.TcPOU)

## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
| ---- | ---- | -------- | -------------- | ----------- |
| `i_fRawValue` | Input | `LREAL` | | Raw/Un-scaled value of analogue input in engineering units |
| `i_fRawMinValue` | Input | `LREAL` | | Min value of input |
| `i_fRawMaxValue` | Input | `LREAL` | | Max value of input |
| `i_fScaledMinValue` | Input | `LREAL` | | Min value of output |
| `i_fScaledMaxValue` | Input | `LREAL` | | Max value of output |
| `i_bCfgLimitValToMinMax` | Input | `BOOL` | | Limit the scaled value to the min max scaled value |
| `q_fOutputValue` | Output | `LREAL` | | Scaled value output |
| `m_Main` | Method | `` | | Main method of the FB |
| `p_sInstancePath` | Property | `T_MaxString` | FB_Base |  |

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
