[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/IO/DigitalInput/FB_DigitalInput.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/IO/DigitalInput/FB_DigitalInput.TcPOU)

# FB_DigitalInput (FUNCTION_BLOCK)

## Description

This functionblock reads in the digital input
The Function can invert and filters (on- and off-delay times) to the digital input according to the configuration (ST_DigitalInput_Config). 
It also gives One Shot Rising (OSR) and One Shot Falling (OSF) as output, filtered and unfiltered. 
Locally, simulation value can be set to overwrite the hardware value

## Declaration

```st
(* This functionblock reads in the digital input

The Function can invert and filters (on- and off-delay times) to the digital input according to the configuration (ST_DigitalInput_Config). 
It also gives One Shot Rising (OSR) and One Shot Falling (OSF) as output, filtered and unfiltered. 
Locally, simulation value can be set to overwrite the hardware value *)
FUNCTION_BLOCK FB_DigitalInput EXTENDS FB_Base IMPLEMENTS ITF_IO_DigitalInput
VAR_INPUT
	i_stConfig				: ST_DigitalInput_Config;			(* Config Interface *)
END_VAR
VAR_OUTPUT 
	q_bStaInput				: BOOL;				// value input (can be inverted) 
	q_bStaInputRaw			: BOOL;				// Raw value input (can be inverted), without filtering and delays
	q_bStaInputOsr			: BOOL;				// one shot rising edge value input
	q_bStaInputOsf			: BOOL;				// one shot falling edge value input 
	q_bStaInputRawOsr		: BOOL;				// one shot rising edge raw value input 
	q_bStaInputRawOsf		: BOOL;				// one shot falling edge raw value input 
END_VAR
VAR
	I_bIn AT %I*			: BOOL;			// IO var 
	// local var 
	s_bStaInput				: BOOL;			// Raw (inverted) input
	s_bStaInputFiltered		: BOOL;			// Filtered input
	s_bStaInputPrev			: BOOL;
	s_tonShiftTime			: TP;			// Shiftondelay 
	s_tmShiftDuration		: TIME;			// Shift signal duration 
	
	s_osrStaInputFilt		: R_TRIG;
	s_osfStaInputFilt		: F_TRIG;

// Simulation
	s_bStaSimulation_On		: BOOL;
	s_bActSimulation_Value	: BOOL;				// value for testing
END_VAR
```

## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_stConfig` | [ST_DigitalInput_Config](ST_DigitalInput_Config-%28DUT%29-GBL) | `` | Config Interface |

## Outputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `q_bStaInput` | `BOOL` | `` | value input (can be inverted) |
| `q_bStaInputRaw` | `BOOL` | `` | Raw value input (can be inverted), without filtering and delays |
| `q_bStaInputOsr` | `BOOL` | `` | one shot rising edge value input |
| `q_bStaInputOsf` | `BOOL` | `` | one shot falling edge value input |
| `q_bStaInputRawOsr` | `BOOL` | `` | one shot rising edge raw value input |
| `q_bStaInputRawOsf` | `BOOL` | `` | one shot falling edge raw value input |

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_bStaInput` | `BOOL` | `` | Raw (inverted) input |
| `s_bStaInputFiltered` | `BOOL` | `` | Filtered input |
| `s_bStaInputPrev` | `BOOL` | `` |  |
| `s_tonShiftTime` | `TP` | `` | Shiftondelay |
| `s_tmShiftDuration` | `TIME` | `` | Shift signal duration |
| `s_osrStaInputFilt` | `R_TRIG` | `` |  |
| `s_osfStaInputFilt` | `F_TRIG` | `` |  |
| `s_bStaSimulation_On` | `BOOL` | `` | Simulation |
| `s_bActSimulation_Value` | `BOOL` | `` | value for testing |

## Methods

| Name | Returns |
| ---- | ------- |
| `m_Filter` | `` |
| `m_Main` | `` |
| `m_SimulationOff` | `` |
| `m_SimulationOn` | `` |

## Properties

| Name | Type |
| ---- | ---- |
| `p_bStaValue` | `` |
| `p_bStaValueOsf` | `` |
| `p_bStaValueOsr` | `` |
| `p_bStaValueRaw` | `` |
| `p_bStaValueRawOsf` | `` |
| `p_bStaValueRawOsr` | `` |
| `p_rstConfig` | `` |
