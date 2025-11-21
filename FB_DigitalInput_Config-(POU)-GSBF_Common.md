[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

# FB_DigitalInput_Config (FUNCTION_BLOCK)

Source: [GSBF_Common/POUs/5_Auxiliary/IO/DigitalInput/_Config/FB_DigitalInput_Config.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/IO/DigitalInput/_Config/FB_DigitalInput_Config.TcPOU)

## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
| ---- | ---- | -------- | -------------- | ----------- |
| `p_bCfgInvert` | Property | `Bool` | | Get/Set configuration |
| `p_tmOffDelay` | Property | `TIME` | | Get/Set configuration |
| `p_tmOnDelay` | Property | `TIME` | | Get/Set configuration |
| `m_Main` | Method | `` | FB_Base | Main method of the FB |
| `p_sInstancePath` | Property | `T_MaxString` | FB_Base |  |

## Declaration

```st
FUNCTION_BLOCK FB_DigitalInput_Config EXTENDS FB_BaseExt_Config IMPLEMENTS ITF_DigitalInput_Config
VAR
	s_bCfgInvert		: BOOL := FALSE;		// Configuration: invert the input
	s_tmOnDelay			: TIME := T#0MS;		// Ondelay in ms 
	s_tmOffDelay		: TIME := T#0MS;		// Offdelay in ms
END_VAR
```

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_bCfgInvert` | `BOOL` | `FALSE` | Configuration: invert the input |
| `s_tmOnDelay` | `TIME` | `T#0MS` | Ondelay in ms |
| `s_tmOffDelay` | `TIME` | `T#0MS` | Offdelay in ms |

## Properties

| Name | Type |
| ---- | ---- |
| `p_bCfgInvert` | `Bool` |
| `p_tmOffDelay` | `TIME` |
| `p_tmOnDelay` | `TIME` |
