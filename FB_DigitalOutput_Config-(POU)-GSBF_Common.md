[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

# FB_DigitalOutput_Config (FUNCTION_BLOCK)

Source: [GSBF_Common/POUs/5_Auxiliary/IO/DigitalOutput/_Config/FB_DigitalOutput_Config.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/IO/DigitalOutput/_Config/FB_DigitalOutput_Config.TcPOU)

## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
| ---- | ---- | -------- | -------------- | ----------- |
| `p_bCfgInvert` | Property | `Bool` | | Get/Set configuration |
| `m_Main` | Method | `` | FB_Base | Main method of the FB |
| `p_sInstancePath` | Property | `T_MaxString` | FB_Base |  |

## Declaration

```st
FUNCTION_BLOCK FB_DigitalOutput_Config EXTENDS FB_Base IMPLEMENTS ITF_DigitalOutput_Config
VAR
	s_bCfgInvert		: BOOL := FALSE;		// configuration: invert the input
END_VAR
```

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_bCfgInvert` | `BOOL` | `FALSE` | configuration: invert the input |

## Properties

| Name | Type |
| ---- | ---- |
| `p_bCfgInvert` | `Bool` |
