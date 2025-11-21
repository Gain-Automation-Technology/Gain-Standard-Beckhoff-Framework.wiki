[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

# FB_DigitalOutput (FUNCTION_BLOCK)

Source: [GSBF_Common/POUs/5_Auxiliary/IO/DigitalOutput/FB_DigitalOutput.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/IO/DigitalOutput/FB_DigitalOutput.TcPOU)

## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
| ---- | ---- | -------- | -------------- | ----------- |
| `m_ForceOff` | Method | `` | | Turn force value off and reset the force value.
Returns TRUE if forcing is not turned off. |
| `m_ForceOn` | Method | `` | | Turn force value on and set the value with i_bValue.
Returns TRUE if forcing is turned on. |
| `m_Main` | Method | `` | | Main method of the FB |
| `p_bValue` | Property | `BOOL` | | Requested value for output (can be inverted) |
| `p_itfConfig` | Property | `ITF_DigitalOutput_Config` | | Gets the interface to the configuration |
| `p_sInstancePath` | Property | `T_MaxString` | FB_Base |  |

## Description

This functionblock writes the digital output to the hardware
The Function can invert the digital output according to the configuration (ST_DigitalOutput_Config). 
It also gives the possibility to locally force the digital output.

## Declaration

```st
(* This functionblock writes the digital output to the hardware

The Function can invert the digital output according to the configuration (ST_DigitalOutput_Config). 
It also gives the possibility to locally force the digital output. *)
FUNCTION_BLOCK FB_DigitalOutput EXTENDS FB_BaseExt IMPLEMENTS ITF_DigitalOutput
VAR
// Config
	s_itfConfig							: ITF_DigitalOutput_Config := s_fbConfig;		// Configuration struct as an interface
	{attribute 'hide'}
	s_fbConfig							: FB_DigitalOutput_Config;

// Statistics
	s_itfStatistics						: ITF_BaseExt_Statistics := s_fbStatistics;
	{attribute 'hide'}
	s_fbStatistics						: FB_BaseExt_Statistics;
	
// Forcing
	s_bStaForce_On						: BOOL;
	s_bActForce_Value					: BOOL;
                            			
// IO                       	
	Q_bOut AT %Q*						: BOOL;							//  IO var 
	s_bReqOutput						: BOOL;							// requested value for output (can be inverted)
	s_bFirstCycle						: BOOL := TRUE;
END_VAR
```

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_itfConfig` | [ITF_DigitalOutput_Config](ITF_DigitalOutput_Config-%28ITF%29-GSBF_Common) | `s_fbConfig` | Configuration struct as an interface |
| `s_fbConfig` | [FB_DigitalOutput_Config](FB_DigitalOutput_Config-%28POU%29-GSBF_Common) | `` |  |
| `s_itfStatistics` | [ITF_BaseExt_Statistics](ITF_BaseExt_Statistics-%28ITF%29-GSBF_Common) | `s_fbStatistics` | Statistics |
| `s_fbStatistics` | [FB_BaseExt_Statistics](FB_BaseExt_Statistics-%28POU%29-GSBF_Common) | `` |  |
| `s_bStaForce_On` | `BOOL` | `` | Forcing |
| `s_bActForce_Value` | `BOOL` | `` |  |
| `s_bReqOutput` | `BOOL` | `` | requested value for output (can be inverted) |
| `s_bFirstCycle` | `BOOL` | `TRUE` |  |

## Methods

| Name | Returns |
| ---- | ------- |
| `_m_InitInterfaces` | `BOOL` |
| `m_ForceOff` | `` |
| `m_ForceOn` | `` |
| `m_Main` | `` |

## Properties

| Name | Type |
| ---- | ---- |
| `p_bValue` | `BOOL` |
| `p_itfConfig` | `ITF_DigitalOutput_Config` |
