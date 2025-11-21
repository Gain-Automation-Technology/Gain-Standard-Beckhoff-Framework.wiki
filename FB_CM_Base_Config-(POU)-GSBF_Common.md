[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

# FB_CM_Base_Config (FUNCTION_BLOCK)

Source: [GSBF_Common/POUs/4_Control_Modules/Base/_Config/FB_CM_Base_Config.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Base/_Config/FB_CM_Base_Config.TcPOU)

## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
| ---- | ---- | -------- | -------------- | ----------- |
| `p_stCfgEventEntry` | Property | `TcEventEntry` | | Optional. Event entry |
| `m_Main` | Method | `` | FB_Base | Main method of the FB |
| `p_sInstancePath` | Property | `T_MaxString` | FB_Base |  |

## Declaration

```st
FUNCTION_BLOCK FB_CM_Base_Config EXTENDS FB_BaseExt_Config IMPLEMENTS ITF_CM_Base_Config
VAR
	s_bCfgEnable			: BOOL	:= TRUE;
	s_stCfgEventEntry		: TcEventEntry;
END_VAR
```

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_bCfgEnable` | `BOOL` | `TRUE` |  |
| `s_stCfgEventEntry` | `TcEventEntry` | `` |  |

## Properties

| Name | Type |
| ---- | ---- |
| `p_stCfgEventEntry` | `TcEventEntry` |
