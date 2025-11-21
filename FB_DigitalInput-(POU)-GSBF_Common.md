[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

# FB_DigitalInput (FUNCTION_BLOCK)

Source: [GSBF_Common/POUs/5_Auxiliary/IO/DigitalInput/FB_DigitalInput.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/IO/DigitalInput/FB_DigitalInput.TcPOU)

## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
| ---- | ---- | -------- | -------------- | ----------- |
| `m_Filter` | Method | `` | | Filter the input value by shift, on-delay and off-delay times 
Returns filtered value 
NOTE: When the Shift time is set to, for example, 60s, then only the first osr and osf signal during the shift time is used. 
The other osr and osf signals during the 60s are ignored! Loss of signals is possible! |
| `m_Main` | Method | `` | | Main method of the FB |
| `m_Simulation` | Method | `` | | Method to turn the simulation on and set simulation value with i_bValue.
Returns TRUE if simulation is turned ON. |
| `p_bStaValue` | Property | `BOOL` | | Filtered value input (can be inverted) |
| `p_bStaValueOsf` | Property | `BOOL` | | Filtered value input (can be inverted) one shot falling edge value input |
| `p_bStaValueOsr` | Property | `BOOL` | | Filtered value input (can be inverted) one shot rising edge value input |
| `p_bStaValueRaw` | Property | `BOOL` | | Unfiltered value input (can be inverted) |
| `p_bStaValueRawOsf` | Property | `BOOL` | | Unfiltered value input (can be inverted) one shot falling edge raw value input |
| `p_bStaValueRawOsr` | Property | `BOOL` | | Unfiltered value input (can be inverted) one shot rising edge raw value input |
| `p_itfConfig` | Property | `ITF_DigitalInput_Config` | | Gets the interface to the configuration |
| `p_sInstancePath` | Property | `T_MaxString` | FB_Base |  |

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
	s_bStaInputPrevFiltered				: BOOL;         				
	s_bStaInputPrevRaw					: BOOL;         				
	s_tonShiftTime						: TP;							// Shiftondelay 
	s_tmShiftDuration					: TIME;							// Shift signal duration 
	s_bFirstCycle						: BOOL := TRUE;                                	                				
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
| `s_itfConfig` | [ITF_DigitalInput_Config](ITF_DigitalInput_Config-%28ITF%29-GSBF_Common) | `s_fbConfig` | Configuration struct as an interface |
| `s_fbConfig` | [FB_DigitalInput_Config](FB_DigitalInput_Config-%28POU%29-GSBF_Common) | `` |  |
| `s_itfStatistics` | [ITF_BaseExt_Statistics](ITF_BaseExt_Statistics-%28ITF%29-GSBF_Common) | `s_fbStatistics` | Statistics |
| `s_fbStatistics` | [FB_BaseExt_Statistics](FB_BaseExt_Statistics-%28POU%29-GSBF_Common) | `` |  |
| `s_bStaInput` | `BOOL` | `` | Processed input value |
| `s_bStaInputFiltered` | `BOOL` | `` | Filtered input |
| `s_bStaInputRaw` | `BOOL` | `` | Raw value input (can be inverted), without filtering and delays |
| `s_bStaInputOsr` | `BOOL` | `` | One shot rising edge value input |
| `s_bStaInputOsf` | `BOOL` | `` | One shot falling edge value input |
| `s_bStaInputRawOsr` | `BOOL` | `` | One shot rising edge raw value input |
| `s_bStaInputRawOsf` | `BOOL` | `` | One shot falling edge raw value input |
| `s_bStaInputPrevFiltered` | `BOOL` | `` |  |
| `s_bStaInputPrevRaw` | `BOOL` | `` |  |
| `s_tonShiftTime` | `TP` | `` | Shiftondelay |
| `s_tmShiftDuration` | `TIME` | `` | Shift signal duration |
| `s_bFirstCycle` | `BOOL` | `TRUE` |  |
| `s_bStaSimulation_On` | `BOOL` | `` | Simulation |
| `s_bActSimulation_Value` | `BOOL` | `` | Value for testing |

## Methods

| Name | Returns |
| ---- | ------- |
| `_m_InitInterfaces` | `BOOL` |
| `m_Filter` | `` |
| `m_Main` | `` |
| `m_Simulation` | `` |

## Properties

| Name | Type |
| ---- | ---- |
| `p_bStaValue` | `BOOL` |
| `p_bStaValueOsf` | `BOOL` |
| `p_bStaValueOsr` | `BOOL` |
| `p_bStaValueRaw` | `BOOL` |
| `p_bStaValueRawOsf` | `BOOL` |
| `p_bStaValueRawOsr` | `BOOL` |
| `p_itfConfig` | `ITF_DigitalInput_Config` |
