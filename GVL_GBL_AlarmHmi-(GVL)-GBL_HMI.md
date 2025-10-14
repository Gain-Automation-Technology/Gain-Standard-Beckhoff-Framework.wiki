[Home](Home) · [GVLs](GVLs) · [GBL_HMI](GBL_HMI-library)

Source: [GBL_HMI/GVLs/GVL_GBL_AlarmHmi.TcGVL](https://github.com/Gain-Automation-Technology/GBL_HMI/blob/main/GBL_HMI/GVLs/GVL_GBL_AlarmHmi.TcGVL)

# GVL_GBL_AlarmHmi (GVL)

## Variables

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `g_astMsgConfig` |`ARRAY[0..c_nMaxMsgWords, 0..c_nMaxMsgBits] OF ST_Cfg_Alarm`| `` | Messages arrays |
| `g_anMsgActive` |`ARRAY[0..c_nMaxMsgWords] OF WORD`| `` |  |
| `g_astMsgAdditionalInfo` |`ARRAY[0..c_nMaxMsgInList] OF ST_AddVal_Alarm`| `` |  |
| `g_nActConfigMsgWord` |`INT`| `` |  |
| `g_nActConfigMsgBit` |`INT`| `` |  |

