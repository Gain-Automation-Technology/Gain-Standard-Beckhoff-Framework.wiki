[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/PID/FB_PidController.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/PID/FB_PidController.TcPOU)

# FB_PidController (FUNCTION_BLOCK)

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
