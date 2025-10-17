[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/IO/DigitalOutput/FB_DigitalOutput.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/IO/DigitalOutput/FB_DigitalOutput.TcPOU)

# FB_DigitalOutput (FUNCTION_BLOCK)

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
END_VAR
```

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_itfConfig` | `ITF_DigitalOutput_Config` | `s_fbConfig` | Configuration struct as an interface |
| `s_fbConfig` | `FB_DigitalOutput_Config` | `` |  |
| `s_itfStatistics` | `ITF_BaseExt_Statistics` | `s_fbStatistics` | Statistics |
| `s_fbStatistics` | `FB_BaseExt_Statistics` | `` |  |
| `s_bStaForce_On` | `BOOL` | `` | Forcing |
| `s_bActForce_Value` | `BOOL` | `` |  |
| `s_bReqOutput` | `BOOL` | `` | requested value for output (can be inverted) |

## Methods

| Name | Returns |
| ---- | ------- |
| `_m_InitInterfaces` | `BOOL;` |
| `m_ForceOff` | `` |
| `m_ForceOn` | `` |
| `m_Main` | `` |

## Properties

| Name | Type |
| ---- | ---- |
| `p_bValue` | `` |
| `p_itfConfig` | `` |
