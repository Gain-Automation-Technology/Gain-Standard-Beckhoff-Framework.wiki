[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/IO/AnalogOutput/FB_AnalogOutput.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/IO/AnalogOutput/FB_AnalogOutput.TcPOU)

# FB_AnalogOutput (FUNCTION_BLOCK)

## Description

This functionblock writes an analog output
The Function scales engineering value to the raw output value according to the output configuration (ST_AnalogOutput_Config). 
It also gives the possibility to locally force the analog output.

## Declaration

```st
(* This functionblock writes an analog output

The Function scales engineering value to the raw output value according to the output configuration (ST_AnalogOutput_Config). 
It also gives the possibility to locally force the analog output. *)
FUNCTION_BLOCK FB_AnalogOutput EXTENDS FB_BaseExt IMPLEMENTS ITF_AnalogOutput
VAR
// Config
	s_itfConfig							: ITF_AnalogOutput_config := s_fbConfig;		// Configuration struct as an interface
	{attribute 'hide'}
	s_fbConfig							: FB_AnalogOutput_Config;

// Statistics
	s_itfStatistics						: ITF_BaseExt_Statistics := s_fbStatistics;
	{attribute 'hide'}
	s_fbStatistics						: FB_BaseExt_Statistics;
	
// Local var
	s_fValue							: LREAL;						// Output data value in engineering units
	s_fbScaleOutput						: FB_Scale;						// FB for scaling Output
                        				
// Forcing	            				
	s_bStaForce_On						: BOOL;
	s_fActForce_Value					: LREAL;
                        				
// IO                   	
	Q_nStaValue 				AT %Q*	: INT;							// IO var 
END_VAR
```

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_itfConfig` | `ITF_AnalogOutput_config` | `s_fbConfig` | Configuration struct as an interface |
| `s_fbConfig` | `FB_AnalogOutput_Config` | `` |  |
| `s_itfStatistics` | `ITF_BaseExt_Statistics` | `s_fbStatistics` | Statistics |
| `s_fbStatistics` | `FB_BaseExt_Statistics` | `` |  |
| `s_fValue` | `LREAL` | `` | Output data value in engineering units |
| `s_fbScaleOutput` | `FB_Scale` | `` | FB for scaling Output |
| `s_bStaForce_On` | `BOOL` | `` | Forcing |
| `s_fActForce_Value` | `LREAL` | `` |  |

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
| `p_fStaValueRaw` | `` |
| `p_fValue` | `` |
| `p_itfConfig` | `` |
