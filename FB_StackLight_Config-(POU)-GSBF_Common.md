[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

# FB_StackLight_Config (FUNCTION_BLOCK)

Source: [GSBF_Common/POUs/5_Auxiliary/StackLight/_Config/FB_StackLight_Config.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/StackLight/_Config/FB_StackLight_Config.TcPOU)

## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
| ---- | ---- | -------- | -------------- | ----------- |
| `p_itfDoHorn` | Property | `ITF_DigitalOutput_Config` | | Get/Set configuration |
| `p_itfDoStackLight_Blue` | Property | `ITF_DigitalOutput_Config` | | Get/Set configuration |
| `p_itfDoStackLight_Green` | Property | `ITF_DigitalOutput_Config` | | Get/Set configuration |
| `p_itfDoStackLight_Orange` | Property | `ITF_DigitalOutput_Config` | | Get/Set configuration |
| `p_itfDoStackLight_Red` | Property | `ITF_DigitalOutput_Config` | | Get/Set configuration |
| `p_itfDoStackLight_White` | Property | `ITF_DigitalOutput_Config` | | Get/Set configuration |
| `p_tmStackLight_FlashTime` | Property | `TIME` | | Get/Set configuration |
| `m_Main` | Method | `` | FB_Base | Main method of the FB |
| `p_sInstancePath` | Property | `T_MaxString` | FB_Base |  |

## Declaration

```st
FUNCTION_BLOCK FB_StackLight_Config EXTENDS FB_BaseExt_Config IMPLEMENTS ITF_StackLight_Config
VAR
	// Digital outputs
	s_itfDoStackLight_Red				: ITF_DigitalOutput_Config;
	s_itfDoStackLight_Orange			: ITF_DigitalOutput_Config;
	s_itfDoStackLight_Blue				: ITF_DigitalOutput_Config;
	s_itfDoStackLight_Green				: ITF_DigitalOutput_Config;
	s_itfDoStackLight_White				: ITF_DigitalOutput_Config;
	s_itfDoHorn							: ITF_DigitalOutput_Config;
	
	// Others
	s_tmStackLight_FlashTime			: TIME := T#500MS;	// Duration of a flash of the stacklights.
	
END_VAR
```

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_itfDoStackLight_Red` | [ITF_DigitalOutput_Config](ITF_DigitalOutput_Config-%28ITF%29-GSBF_Common) | `` | Digital outputs |
| `s_itfDoStackLight_Orange` | [ITF_DigitalOutput_Config](ITF_DigitalOutput_Config-%28ITF%29-GSBF_Common) | `` |  |
| `s_itfDoStackLight_Blue` | [ITF_DigitalOutput_Config](ITF_DigitalOutput_Config-%28ITF%29-GSBF_Common) | `` |  |
| `s_itfDoStackLight_Green` | [ITF_DigitalOutput_Config](ITF_DigitalOutput_Config-%28ITF%29-GSBF_Common) | `` |  |
| `s_itfDoStackLight_White` | [ITF_DigitalOutput_Config](ITF_DigitalOutput_Config-%28ITF%29-GSBF_Common) | `` |  |
| `s_itfDoHorn` | [ITF_DigitalOutput_Config](ITF_DigitalOutput_Config-%28ITF%29-GSBF_Common) | `` |  |
| `s_tmStackLight_FlashTime` | `TIME` | `T#500MS` | Duration of a flash of the stacklights. |

## Properties

| Name | Type |
| ---- | ---- |
| `p_itfDoHorn` | `ITF_DigitalOutput_Config` |
| `p_itfDoStackLight_Blue` | `ITF_DigitalOutput_Config` |
| `p_itfDoStackLight_Green` | `ITF_DigitalOutput_Config` |
| `p_itfDoStackLight_Orange` | `ITF_DigitalOutput_Config` |
| `p_itfDoStackLight_Red` | `ITF_DigitalOutput_Config` |
| `p_itfDoStackLight_White` | `ITF_DigitalOutput_Config` |
| `p_tmStackLight_FlashTime` | `TIME` |
