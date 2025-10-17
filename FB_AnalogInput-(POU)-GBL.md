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
FUNCTION_BLOCK FB_AnalogInput EXTENDS FB_BaseExt IMPLEMENTS ITF_AnalogInput
VAR
// Config
	s_itfConfig							: ITF_AnalogInput_Config := s_fbConfig;		// Configuration struct as an interface
	{attribute 'hide'}
	s_fbConfig							: FB_AnalogInput_Config;

// Statistics
	s_itfStatistics						: ITF_BaseExt_Statistics := s_fbStatistics;
	{attribute 'hide'}
	s_fbStatistics						: FB_BaseExt_Statistics;
	
// Local var 
	s_fStaValue							: LREAL;						// Scaled and filtered value of analogue input
	s_fStaValueRaw						: LREAL;						// Raw value of analogue input
	s_bStaOverrange						: BOOL;							// Input value at overrange 
	s_bStaUnderrange					: BOOL;							// Input value at underrange
	s_bStaError							: BOOL;							// Input value has an error
	s_fbScaleInput						: FB_Scale;						// FB for scaling input
	s_fStaValueScaled					: LREAL;						// Scaled value
	s_fStaValueFiltered					: LREAL;						// Filtered (and scaled) value
                            			
// Simulation               			
	s_bStaSimulation_On					: BOOL;
	s_fActSimulation_Value				: LREAL;						// value for testing
	                        			
// IO                       			
	I_nActValue 				AT %I*	: INT;							// IO var 
	I_bStaOverrange 			AT %I*	: BOOL;							// status overrange analogue input 
	I_bStaUnderrange 			AT %I*	: BOOL;							// status underrange analogue input 
	I_bStaError 				AT %I*	: BOOL;							// status error analogue input 
END_VAR
```

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_itfConfig` | `ITF_AnalogInput_Config` | `s_fbConfig` | Configuration struct as an interface |
| `s_fbConfig` | `FB_AnalogInput_Config` | `` |  |
| `s_itfStatistics` | `ITF_BaseExt_Statistics` | `s_fbStatistics` | Statistics |
| `s_fbStatistics` | `FB_BaseExt_Statistics` | `` |  |
| `s_fStaValue` | `LREAL` | `` | Scaled and filtered value of analogue input |
| `s_fStaValueRaw` | `LREAL` | `` | Raw value of analogue input |
| `s_bStaOverrange` | `BOOL` | `` | Input value at overrange |
| `s_bStaUnderrange` | `BOOL` | `` | Input value at underrange |
| `s_bStaError` | `BOOL` | `` | Input value has an error |
| `s_fbScaleInput` | `FB_Scale` | `` | FB for scaling input |
| `s_fStaValueScaled` | `LREAL` | `` | Scaled value |
| `s_fStaValueFiltered` | `LREAL` | `` | Filtered (and scaled) value |
| `s_bStaSimulation_On` | `BOOL` | `` | Simulation |
| `s_fActSimulation_Value` | `LREAL` | `` | value for testing |

## Methods

| Name | Returns |
| ---- | ------- |
| `_m_InitInterfaces` | `BOOL;` |
| `m_Filter` | `LREAL // Filtered value used at q_fStaValue and p_fStaValue` |
| `m_Main` | `` |
| `m_Simulation` | `BOOL` |

## Properties

| Name | Type |
| ---- | ---- |
| `p_bStaError` | `` |
| `p_bStaOverrange` | `` |
| `p_bStaUnderrange` | `` |
| `p_fStaValue` | `` |
| `p_fStaValueRaw` | `` |
| `p_itfConfig` | `` |
