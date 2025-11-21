[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

# FB_PushButtonLight_Config (FUNCTION_BLOCK)

Source: [GSBF_Common/POUs/5_Auxiliary/IO/PushButtonLight/_Config/FB_PushButtonLight_Config.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/IO/PushButtonLight/_Config/FB_PushButtonLight_Config.TcPOU)

## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
| ---- | ---- | -------- | -------------- | ----------- |
| `p_itfLight` | Property | `ITF_Light_Config` | | Get/Set configuration |
| `p_itfPushButton` | Property | `ITF_DigitalInput_Config` | | Get/Set configuration |
| `m_Main` | Method | `` | FB_Base | Main method of the FB |
| `p_sInstancePath` | Property | `T_MaxString` | FB_Base |  |

## Declaration

```st
FUNCTION_BLOCK FB_PushButtonLight_Config EXTENDS FB_BaseExt_Config IMPLEMENTS ITF_PushButtonLight_Config
VAR
	s_itfPushButton			: ITF_DigitalInput_Config;		// Config for digital input push button
	s_itfLIght				: ITF_Light_Config;				// Config for light output
END_VAR
```

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_itfPushButton` | [ITF_DigitalInput_Config](ITF_DigitalInput_Config-%28ITF%29-GSBF_Common) | `` | Config for digital input push button |
| `s_itfLIght` | [ITF_Light_Config](ITF_Light_Config-%28ITF%29-GSBF_Common) | `` | Config for light output |

## Properties

| Name | Type |
| ---- | ---- |
| `p_itfLight` | `ITF_Light_Config` |
| `p_itfPushButton` | `ITF_DigitalInput_Config` |
