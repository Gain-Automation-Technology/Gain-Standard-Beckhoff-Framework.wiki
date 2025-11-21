[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

# FB_AnalogOutput (FUNCTION_BLOCK)

Source: [GSBF_Common/POUs/5_Auxiliary/IO/AnalogOutput/FB_AnalogOutput.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/IO/AnalogOutput/FB_AnalogOutput.TcPOU)

## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
| ---- | ---- | -------- | -------------- | ----------- |
| `m_ForceOff` | Method | `` | | Turn force value off and reset the force value.
Returns TRUE if forcing is not turned off. |
| `m_ForceOn` | Method | `` | | Turn force value on and set the value with i_fValue.
Returns TRUE if forcing is turned on. |
| `m_Main` | Method | `` | | Main method of the FB |
| `p_fStaValueRaw` | Property | `LREAL` | | Raw value of analogue output |
| `p_fValue` | Property | `LREAL` | | Output data value in engineering units |
| `p_itfConfig` | Property | `ITF_AnalogOutput_Config` | | Gets the interface to the configuration |
| `p_sInstancePath` | Property | `T_MaxString` | FB_Base |  |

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
| `s_itfConfig` | [ITF_AnalogOutput_config](ITF_AnalogOutput_config-%28ITF%29-GSBF_Common) | `s_fbConfig` | Configuration struct as an interface |
| `s_fbConfig` | [FB_AnalogOutput_Config](FB_AnalogOutput_Config-%28POU%29-GSBF_Common) | `` |  |
| `s_itfStatistics` | [ITF_BaseExt_Statistics](ITF_BaseExt_Statistics-%28ITF%29-GSBF_Common) | `s_fbStatistics` | Statistics |
| `s_fbStatistics` | [FB_BaseExt_Statistics](FB_BaseExt_Statistics-%28POU%29-GSBF_Common) | `` |  |
| `s_fValue` | `LREAL` | `` | Output data value in engineering units |
| `s_fbScaleOutput` | [FB_Scale](FB_Scale-%28POU%29-GSBF_Common) | `` | FB for scaling Output |
| `s_bStaForce_On` | `BOOL` | `` | Forcing |
| `s_fActForce_Value` | `LREAL` | `` |  |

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
| `p_fStaValueRaw` | `LREAL` |
| `p_fValue` | `LREAL` |
| `p_itfConfig` | `ITF_AnalogOutput_Config` |
