[Home](Home) · [GVLs](GVLs) · [GBL](GBL-library)

Source: [GBL/GVLs/GVL_Logger.TcGVL](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/GVLs/GVL_Logger.TcGVL)

# GVL_Logger (GVL)

## Variables

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `g_fbGBL_Logger` |`FB_GBL_Logger`| `` | Logging for debug purpose |
| `g_eCfgEventLog_SeverityLevel` |[E_LogSeverity](E_LogSeverity-%28DUT%29-GBL)| `E_LogSeverity.Debug` |  |
| `g_sCfgEventLog_FileName` |`STRING`| `&#39;PlcLog&#39;` |  |
| `g_sCfgEventLog_FileDir` |`STRING`| `&#39;C:\Beckhoff_PLC\Log&#39;` |  |
| `g_eCfgEventLog_Type` |`E_LogType`| `E_LogType.OutputAndFile` |  |
| `g_sCfgEventLog_FileExtension` |`STRING[3]`| `&#39;csv&#39;` |  |
| `g_sCfgEventLog_SeparationChars` |`STRING[5]`| `&#39;, &#39;` |  |
| `g_nCfgEventLog_MaxBufferTime` |`UINT`| `60000` | [ms] |
| `g_nErrorCode_FileLogger` |`UDINT`| `` | Status |
| `g_nErrorCode_DBLogger` |`UDINT`| `` |  |
| `g_nErrorCode_OutputLogger` |`UDINT`| `` |  |

