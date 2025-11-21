[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

# FB_AnalogInput_Config (FUNCTION_BLOCK)

Source: [GSBF_Common/POUs/5_Auxiliary/IO/AnalogInput/_Config/FB_AnalogInput_Config.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/IO/AnalogInput/_Config/FB_AnalogInput_Config.TcPOU)

## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
| ---- | ---- | -------- | -------------- | ----------- |
| `p_tmFilterTime` | Property | `TIME` | | Get/Set configuration |
| `m_Main` | Method | `` | FB_Base | Main method of the FB |
| `p_bLimitValToMinMax` | Property | `Bool` | FB_Analog_Config | Get/Set configuration |
| `p_fInMax` | Property | `LReal` | FB_Analog_Config | Get/Set configuration |
| `p_fInMin` | Property | `LReal` | FB_Analog_Config | Get/Set configuration |
| `p_fOutMax` | Property | `LReal` | FB_Analog_Config | Get/Set configuration |
| `p_fOutMin` | Property | `LReal` | FB_Analog_Config | Get/Set configuration |
| `p_sInstancePath` | Property | `T_MaxString` | FB_Base |  |

## Declaration

```st
FUNCTION_BLOCK FB_AnalogInput_Config EXTENDS FB_Analog_Config IMPLEMENTS ITF_AnalogInput_Config
VAR
	s_tmFilterTime		: TIME := T#0MS;		// Filtertime in ms 
END_VAR
```

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_tmFilterTime` | `TIME` | `T#0MS` | Filtertime in ms |

## Properties

| Name | Type |
| ---- | ---- |
| `p_tmFilterTime` | `TIME` |
