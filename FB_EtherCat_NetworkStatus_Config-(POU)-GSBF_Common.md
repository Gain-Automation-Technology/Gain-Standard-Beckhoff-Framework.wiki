[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

# FB_EtherCat_NetworkStatus_Config (FUNCTION_BLOCK)

Source: [GSBF_Common/POUs/5_Auxiliary/Ethercat/EtherCat_NetworkStatus/DUTs/FB_EtherCat_NetworkStatus_Config.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/Ethercat/EtherCat_NetworkStatus/DUTs/FB_EtherCat_NetworkStatus_Config.TcPOU)

## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
| ---- | ---- | -------- | -------------- | ----------- |
| `p_aitfCfgAlmECatSlaveDiag` | Property | `ARRAY[0..3] OF ITF_AlarmHandler_Config` | |  |
| `p_itfCfgAlmECatMaster` | Property | `ITF_AlarmHandler_Config` | |  |

## Declaration

```st
FUNCTION_BLOCK FB_EtherCat_NetworkStatus_Config IMPLEMENTS ITF_EtherCat_NetworkStatus_Config
VAR
	s_aitfCfgAlmECatSlaveDiag	: ARRAY[0..3] OF ITF_AlarmHandler_Config;
	s_itfCfgAlmECatMaster		: ITF_AlarmHandler_Config;
END_VAR
```

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_aitfCfgAlmECatSlaveDiag` | [ARRAY[0..3] OF ITF_AlarmHandler_Config](ITF_AlarmHandler_Config-%28ITF%29-GSBF_Common) | `` |  |
| `s_itfCfgAlmECatMaster` | [ITF_AlarmHandler_Config](ITF_AlarmHandler_Config-%28ITF%29-GSBF_Common) | `` |  |

## Properties

| Name | Type |
| ---- | ---- |
| `p_aitfCfgAlmECatSlaveDiag` | `ARRAY[0..3] OF ITF_AlarmHandler_Config` |
| `p_itfCfgAlmECatMaster` | `ITF_AlarmHandler_Config` |
