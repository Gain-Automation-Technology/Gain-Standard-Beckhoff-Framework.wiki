[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

# FB_PidController (FUNCTION_BLOCK)

Source: [GSBF_Common/POUs/5_Auxiliary/PID/FB_PidController.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/PID/FB_PidController.TcPOU)

## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
| ---- | ---- | -------- | -------------- | ----------- |
| `i_bEnable` | Input | `BOOL` | | Enable |
| `i_fMinOutputValue` | Input | `LREAL` | | Minimal limit for output value |
| `i_fMaxOutputValue` | Input | `LREAL` | | Maximum limit for output value |
| `i_fOutputOffsetValue` | Input | `LREAL` | | Output offset |
| `i_fSetpoint` | Input | `LREAL` | | Setpoint value, target value |
| `i_fProcesValue` | Input | `LREAL` | | Proces value, actual value |
| `i_fDeadbandWidthSetpointRatio` | Input | `LREAL` | | ratio : 1.0 = 100% , 0.0 = 0% |
| `i_fKp` | Input | `LREAL` | | Proportional gain constant |
| `i_fKi` | Input | `LREAL` | | Integral gain constant |
| `i_fKd` | Input | `LREAL` | | Derivative gain constant |
| `i_tmDt` | Input | `TIME` | | PID cycle time |
| `q_fStaOutput` | Output | `LREAL` | | Output value |
| `q_fErrorValue` | Output | `LREAL` | | Error value |
| `m_Main` | Method | `` | | Main method of the FB |
| `p_sInstancePath` | Property | `T_MaxString` | FB_Base |  |

## Description

PID Controller.

## Declaration

```st
(* PID Controller. *)
FUNCTION_BLOCK FB_PidController EXTENDS FB_Base
VAR_INPUT
	i_bEnable					: BOOL;				// Enable
	i_fMinOutputValue			: LREAL;			// Minimal limit for output value
	i_fMaxOutputValue			: LREAL;			// Maximum limit for output value
	i_fOutputOffsetValue		: LREAL;			// Output offset
	i_fSetpoint					: LREAL;			// Setpoint value, target value
	i_fProcesValue				: LREAL;			// Proces value, actual value
	i_fDeadbandWidthSetpointRatio	: LREAL;		(* ratio : 1.0 = 100% , 0.0 = 0%*)
	i_fKp						: LREAL;			// Proportional gain constant
	i_fKi						: LREAL;			// Integral gain constant
	i_fKd						: LREAL;			// Derivative gain constant
	i_tmDt						: TIME;				// PID cycle time
END_VAR
VAR_OUTPUT
	q_fStaOutput				: LREAL;			// Output value
	q_fErrorValue				: LREAL;			// Error value
END_VAR
VAR
//One Shot
	s_osrTrigger		: R_TRIG;
	s_fErrorValue		: LREAL;
	s_fErrorValuePrev	: LREAL;
// Calculated 
	s_fPartKP			: LREAL;
	s_fPartKI			: LREAL;
	s_fPartKD			: LREAL;
	s_tmDt				: TIME;
	s_fDt				: LREAL;
	s_tonTrigger		: TON;
	s_fCv				: LREAL;
	s_fStaOutput		: LREAL;
END_VAR
```

## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_bEnable` | `BOOL` | `` | Enable |
| `i_fMinOutputValue` | `LREAL` | `` | Minimal limit for output value |
| `i_fMaxOutputValue` | `LREAL` | `` | Maximum limit for output value |
| `i_fOutputOffsetValue` | `LREAL` | `` | Output offset |
| `i_fSetpoint` | `LREAL` | `` | Setpoint value, target value |
| `i_fProcesValue` | `LREAL` | `` | Proces value, actual value |
| `i_fDeadbandWidthSetpointRatio` | `LREAL` | `` | ratio : 1.0 = 100% , 0.0 = 0% |
| `i_fKp` | `LREAL` | `` | Proportional gain constant |
| `i_fKi` | `LREAL` | `` | Integral gain constant |
| `i_fKd` | `LREAL` | `` | Derivative gain constant |
| `i_tmDt` | `TIME` | `` | PID cycle time |

## Outputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `q_fStaOutput` | `LREAL` | `` | Output value |
| `q_fErrorValue` | `LREAL` | `` | Error value |

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_osrTrigger` | `R_TRIG` | `` | One Shot |
| `s_fErrorValue` | `LREAL` | `` |  |
| `s_fErrorValuePrev` | `LREAL` | `` |  |
| `s_fPartKP` | `LREAL` | `` | Calculated |
| `s_fPartKI` | `LREAL` | `` |  |
| `s_fPartKD` | `LREAL` | `` |  |
| `s_tmDt` | `TIME` | `` |  |
| `s_fDt` | `LREAL` | `` |  |
| `s_tonTrigger` | `TON` | `` |  |
| `s_fCv` | `LREAL` | `` |  |
| `s_fStaOutput` | `LREAL` | `` |  |

## Methods

| Name | Returns |
| ---- | ------- |
| `m_Main` | `` |
