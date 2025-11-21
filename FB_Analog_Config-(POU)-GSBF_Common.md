[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

# FB_Analog_Config (FUNCTION_BLOCK)

Source: [GSBF_Common/POUs/5_Auxiliary/IO/_DUTs/FB_Analog_Config.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/IO/_DUTs/FB_Analog_Config.TcPOU)

## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
| ---- | ---- | -------- | -------------- | ----------- |
| `p_bLimitValToMinMax` | Property | `Bool` | | Get/Set configuration |
| `p_fInMax` | Property | `LReal` | | Get/Set configuration |
| `p_fInMin` | Property | `LReal` | | Get/Set configuration |
| `p_fOutMax` | Property | `LReal` | | Get/Set configuration |
| `p_fOutMin` | Property | `LReal` | | Get/Set configuration |
| `m_Main` | Method | `` | FB_Base | Main method of the FB |
| `p_sInstancePath` | Property | `T_MaxString` | FB_Base |  |

## Declaration

```st
FUNCTION_BLOCK FB_Analog_Config EXTENDS FB_Base IMPLEMENTS ITF_Analog_Config
VAR
    s_fInMin					: LREAL := 0;				//Min value of analogue input in int
	s_fInMax					: LREAL := 32767;			//Max value of analogue input in int
	s_fOutMin					: LREAL := 0;				//Min value of analogue input in int
	s_fOutMax					: LREAL := 32767;			//Max value of analogue input in int
	s_bLimitValToMinMax			: BOOL := TRUE;				//Limit the scaled value to the min max scaled value
END_VAR
```

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_fInMin` | `LREAL` | `0` | Min value of analogue input in int |
| `s_fInMax` | `LREAL` | `32767` | Max value of analogue input in int |
| `s_fOutMin` | `LREAL` | `0` | Min value of analogue input in int |
| `s_fOutMax` | `LREAL` | `32767` | Max value of analogue input in int |
| `s_bLimitValToMinMax` | `BOOL` | `TRUE` | Limit the scaled value to the min max scaled value |

## Properties

| Name | Type |
| ---- | ---- |
| `p_bLimitValToMinMax` | `Bool` |
| `p_fInMax` | `LReal` |
| `p_fInMin` | `LReal` |
| `p_fOutMax` | `LReal` |
| `p_fOutMin` | `LReal` |
