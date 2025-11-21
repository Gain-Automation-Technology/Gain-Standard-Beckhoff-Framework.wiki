[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

# FB_Light_Config (FUNCTION_BLOCK)

Source: [GSBF_Common/POUs/5_Auxiliary/IO/Light/_Config/FB_Light_Config.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/IO/Light/_Config/FB_Light_Config.TcPOU)

## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
| ---- | ---- | -------- | -------------- | ----------- |
| `p_itfLight` | Property | `ITF_DigitalOutput_Config` | | Get/Set configuration |
| `p_tmCfgFlashTimeOff` | Property | `TIME` | | Get/Set configuration |
| `p_tmCfgFlashTimeOn` | Property | `TIME` | | Get/Set configuration |
| `m_Main` | Method | `` | FB_Base | Main method of the FB |
| `p_sInstancePath` | Property | `T_MaxString` | FB_Base |  |

## Declaration

```st
FUNCTION_BLOCK FB_Light_Config EXTENDS FB_BaseExt_Config IMPLEMENTS ITF_Light_Config
VAR
	s_itfLight					: ITF_DigitalOutput_Config;		(* Config for digital output light *)
	s_tmCfgFlashTimeOn			: TIME := T#500MS;				(* Time flash on *)
	s_tmCfgFlashTimeOff			: TIME := T#500MS;				(* Time flash off *)
END_VAR
```

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_itfLight` | [ITF_DigitalOutput_Config](ITF_DigitalOutput_Config-%28ITF%29-GSBF_Common) | `` | Config for digital output light |
| `s_tmCfgFlashTimeOn` | `TIME` | `T#500MS` | Time flash on |
| `s_tmCfgFlashTimeOff` | `TIME` | `T#500MS` | Time flash off |

## Properties

| Name | Type |
| ---- | ---- |
| `p_itfLight` | `ITF_DigitalOutput_Config` |
| `p_tmCfgFlashTimeOff` | `TIME` |
| `p_tmCfgFlashTimeOn` | `TIME` |
