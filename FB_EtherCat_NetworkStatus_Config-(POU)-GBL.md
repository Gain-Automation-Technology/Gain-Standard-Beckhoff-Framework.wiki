[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/Ethercat/EtherCat_NetworkStatus/DUTs/FB_EtherCat_NetworkStatus_Config.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/Ethercat/EtherCat_NetworkStatus/DUTs/FB_EtherCat_NetworkStatus_Config.TcPOU)

# FB_EtherCat_NetworkStatus_Config (FUNCTION_BLOCK)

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
| `s_aitfCfgAlmECatSlaveDiag` | `ARRAY[0..3] OF ITF_AlarmHandler_Config` | `` |  |
| `s_itfCfgAlmECatMaster` | `ITF_AlarmHandler_Config` | `` |  |

## Properties

| Name | Type |
| ---- | ---- |
| `p_aitfCfgAlmECatSlaveDiag` | `ARRAY[0..3] OF ITF_AlarmHandler_Config` |
| `p_itfCfgAlmECatMaster` | `ITF_AlarmHandler_Config` |
