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
FUNCTION_BLOCK FB_AnalogOutput EXTENDS FB_Base IMPLEMENTS ITF_IO_AnalogOutput
VAR_INPUT
	i_stConfig				: ST_AnalogOutput_Config;			(* Config Interface *)
	i_fValue				: LREAL;					// Output data value in engineering units
END_VAR
VAR
	Q_nStaValue AT %Q*		: INT;						// IO var 
	s_fValue				: LREAL;					// Output data value in engineering units
	s_fbScaleOutput			: FB_Scale;					// FB for scaling Output

// Forcing	
	s_bStaForce_On			: BOOL;
	s_fActForce_Value		: LREAL;

// Simulation
	s_bStaSimulation_On		: BOOL;
END_VAR
```

## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_stConfig` | [ST_AnalogOutput_Config](ST_AnalogOutput_Config-%28DUT%29-GBL) | `` | Config Interface |
| `i_fValue` | `LREAL` | `` | Output data value in engineering units |

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_fValue` | `LREAL` | `` | Output data value in engineering units |
| `s_fbScaleOutput` | `FB_Scale` | `` | FB for scaling Output |
| `s_bStaForce_On` | `BOOL` | `` | Forcing |
| `s_fActForce_Value` | `LREAL` | `` |  |
| `s_bStaSimulation_On` | `BOOL` | `` | Simulation |

## Methods

| Name | Returns |
| ---- | ------- |
| `m_ForceOff` | `` |
| `m_ForceOn` | `` |
| `m_Main` | `` |
| `m_SimulationOff` | `` |
| `m_SimulationOn` | `` |

## Properties

| Name | Type |
| ---- | ---- |
| `p_fStaValue` | `` |
| `p_fStaValueRaw` | `` |
| `p_rstConfig` | `` |
