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
FUNCTION_BLOCK FB_DigitalInput EXTENDS FB_BaseExt IMPLEMENTS ITF_DigitalInput
VAR
// Config
	s_itfConfig							: ITF_DigitalInput_Config := s_fbConfig;		// Configuration struct as an interface
	{attribute 'hide'}
	s_fbConfig							: FB_DigitalInput_Config;

// Statistics
	s_itfStatistics						: ITF_BaseExt_Statistics := s_fbStatistics;
	{attribute 'hide'}
	s_fbStatistics						: FB_BaseExt_Statistics;
	
// Local var 
	s_bStaInput							: BOOL;							// Processed input value
	s_bStaInputFiltered					: BOOL;							// Filtered input
	s_bStaInputRaw						: BOOL;							// Raw value input (can be inverted), without filtering and delays
	s_bStaInputOsr						: BOOL;							// One shot rising edge value input
	s_bStaInputOsf						: BOOL;							// One shot falling edge value input 
	s_bStaInputRawOsr					: BOOL;							// One shot rising edge raw value input 
	s_bStaInputRawOsf					: BOOL;							// One shot falling edge raw value input 
	s_bStaInputPrev						: BOOL;         				
	s_tonShiftTime						: TP;							// Shiftondelay 
	s_tmShiftDuration					: TIME;							// Shift signal duration 
	                                	                				
	s_osrStaInputFilt					: R_TRIG;       				
	s_osfStaInputFilt					: F_TRIG;       				
                                    	                				
// Simulation                       	                				
	s_bStaSimulation_On					: BOOL;         				
	s_bActSimulation_Value				: BOOL;							// Value for testing
	                                	                				
// IO                           	                	
	I_bIn 						AT %I*	: BOOL;							
END_VAR
```

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_itfConfig` | `ITF_DigitalInput_Config` | `s_fbConfig` | Configuration struct as an interface |
| `s_fbConfig` | `FB_DigitalInput_Config` | `` |  |
| `s_itfStatistics` | `ITF_BaseExt_Statistics` | `s_fbStatistics` | Statistics |
| `s_fbStatistics` | `FB_BaseExt_Statistics` | `` |  |
| `s_bStaInput` | `BOOL` | `` | Processed input value |
| `s_bStaInputFiltered` | `BOOL` | `` | Filtered input |
| `s_bStaInputRaw` | `BOOL` | `` | Raw value input (can be inverted), without filtering and delays |
| `s_bStaInputOsr` | `BOOL` | `` | One shot rising edge value input |
| `s_bStaInputOsf` | `BOOL` | `` | One shot falling edge value input |
| `s_bStaInputRawOsr` | `BOOL` | `` | One shot rising edge raw value input |
| `s_bStaInputRawOsf` | `BOOL` | `` | One shot falling edge raw value input |
| `s_bStaInputPrev` | `BOOL` | `` |  |
| `s_tonShiftTime` | `TP` | `` | Shiftondelay |
| `s_tmShiftDuration` | `TIME` | `` | Shift signal duration |
| `s_osrStaInputFilt` | `R_TRIG` | `` |  |
| `s_osfStaInputFilt` | `F_TRIG` | `` |  |
| `s_bStaSimulation_On` | `BOOL` | `` | Simulation |
| `s_bActSimulation_Value` | `BOOL` | `` | Value for testing |

## Methods

| Name | Returns |
| ---- | ------- |
| `_m_InitInterfaces` | `BOOL;` |
| `m_Filter` | `` |
| `m_Main` | `` |
| `m_Simulation` | `` |

## Properties

| Name | Type |
| ---- | ---- |
| `p_bStaValue` | `` |
| `p_bStaValueOsf` | `` |
| `p_bStaValueOsr` | `` |
| `p_bStaValueRaw` | `` |
| `p_bStaValueRawOsf` | `` |
| `p_bStaValueRawOsr` | `` |
| `p_itfConfig` | `` |
