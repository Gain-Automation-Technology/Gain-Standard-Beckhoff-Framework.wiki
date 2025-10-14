[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/IO/AnalogInput/FB_AnalogInput.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/IO/AnalogInput/FB_AnalogInput.TcPOU)

# FB_AnalogInput (FUNCTION_BLOCK)

## Description

This functionblock reads in the analog input from the hardware
The Function scales the raw input value to a engineering value according to the input configuration (ST_AnalogInput_Config). 
It can also apply a preconfigured filter time to the output value of the function.
Also, a over and underrange detection is sent to the output. 
Locally, simulation value can be set to overwrite the hardware value

## Declaration

```st
(* This functionblock reads in the analog input from the hardware

The Function scales the raw input value to a engineering value according to the input configuration (ST_AnalogInput_Config). 
It can also apply a preconfigured filter time to the output value of the function.
Also, a over and underrange detection is sent to the output. 
Locally, simulation value can be set to overwrite the hardware value *)
FUNCTION_BLOCK FB_AnalogInput EXTENDS FB_Base IMPLEMENTS ITF_IO_AnalogInput
VAR_INPUT
	i_stConfig				: ST_AnalogInput_Config;			(* Config Interface *)	
END_VAR
VAR_OUTPUT
	q_fStaValue				: LREAL;				// Scaled and filtered value of analogue input
	q_fStaValueRaw			: LREAL;				// Raw value of analogue input
	q_bStaOverrange			: BOOL;					// Input value at overrange 
	q_bStaUnderrange		: BOOL;					// Input value at underrange
	q_bStaError				: BOOL;					// Input value has an error
END_VAR
VAR
	I_nActValue AT %I*		: INT;					// IO var 
	I_bStaOverrange AT %I*	: BOOL;					// status overrange analogue input 
	I_bStaUnderrange AT %I*	: BOOL;					// status underrange analogue input 
	I_bStaError AT %I*		: BOOL;					// status error analogue input 
	s_fbScaleInput			: FB_Scale;				// FB for scaling input
	s_fStaValueScaled		: LREAL;				// Scaled value
	s_fStaValueFiltered		: LREAL;				// Filtered (and scaled) value

// Simulation
	s_bStaSimulation_On		: BOOL;
	s_fActSimulation_Value	: LREAL;				// value for testing
END_VAR
```

## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_stConfig` | [ST_AnalogInput_Config](ST_AnalogInput_Config-%28DUT%29-GBL) | `` | Config Interface |

## Outputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `q_fStaValue` | `LREAL` | `` | Scaled and filtered value of analogue input |
| `q_fStaValueRaw` | `LREAL` | `` | Raw value of analogue input |
| `q_bStaOverrange` | `BOOL` | `` | Input value at overrange |
| `q_bStaUnderrange` | `BOOL` | `` | Input value at underrange |
| `q_bStaError` | `BOOL` | `` | Input value has an error |

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_fbScaleInput` | `FB_Scale` | `` | FB for scaling input |
| `s_fStaValueScaled` | `LREAL` | `` | Scaled value |
| `s_fStaValueFiltered` | `LREAL` | `` | Filtered (and scaled) value |
| `s_bStaSimulation_On` | `BOOL` | `` | Simulation |
| `s_fActSimulation_Value` | `LREAL` | `` | value for testing |

## Methods

| Name | Returns |
| ---- | ------- |
| `m_Filter` | `LREAL // Filtered value used at q_fStaValue and p_fStaValue` |
| `m_Main` | `` |
| `m_SimulationOff` | `BOOL` |
| `m_SimulationOn` | `BOOL` |

## Properties

| Name | Type |
| ---- | ---- |
| `p_bStaError` | `` |
| `p_bStaOverrange` | `` |
| `p_bStaUnderrange` | `` |
| `p_fStaValue` | `` |
| `p_fStaValueRaw` | `` |
| `p_rstConfig` | `` |
