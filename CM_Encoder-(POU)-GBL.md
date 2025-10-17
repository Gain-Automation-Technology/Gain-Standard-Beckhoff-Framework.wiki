[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Motion/CM_Encoder/CM_Encoder.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Motion/CM_Encoder/CM_Encoder.TcPOU)

# CM_Encoder (FUNCTION_BLOCK)

## Declaration

```st
FUNCTION_BLOCK CM_Encoder EXTENDS CM_Encoder_Base IMPLEMENTS ITF_CM_Encoder
VAR
// Config
	s_itfConfig							: ITF_CM_Encoder_Config := s_fbConfig;	// Configuration struct as an interface
	{attribute 'hide'}
	s_fbConfig							: FB_CM_Encoder_Config;

// Statistics
	s_itfStatistics						: ITF_CM_Base_Statistics := s_fbStatistics;
	{attribute 'hide'}
	s_fbStatistics						: FB_CM_Base_Statistics;

// Alarms
	s_itfAlarms							: ITF_CM_Encoder_Alarms := s_fbAlarms;
	{attribute 'hide'}
	s_fbAlarms							: FB_CM_Encoder_Alarms;

	s_fbHardware						: FB_CM_Encoder_Hardware;
END_VAR
```

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_itfConfig` | `ITF_CM_Encoder_Config` | `s_fbConfig` | Configuration struct as an interface |
| `s_fbConfig` | `FB_CM_Encoder_Config` | `` |  |
| `s_itfStatistics` | `ITF_CM_Base_Statistics` | `s_fbStatistics` | Statistics |
| `s_fbStatistics` | `FB_CM_Base_Statistics` | `` |  |
| `s_itfAlarms` | `ITF_CM_Encoder_Alarms` | `s_fbAlarms` |  |
| `s_fbAlarms` | `FB_CM_Encoder_Alarms` | `` |  |
| `s_fbHardware` | `FB_CM_Encoder_Hardware` | `` |  |

## Methods

| Name | Returns |
| ---- | ------- |
| `_m_InitInterfaces` | `BOOL;` |

## Properties

| Name | Type |
| ---- | ---- |
| `p_itfAlarms` | `` |
| `p_itfConfig` | `` |
| `p_itfHardware` | `` |
| `p_itfStatistics` | `` |
