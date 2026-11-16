
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [Data Types](Data-Types) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/Logging/_DUTs/ST_FB_LoggerToRemote.TcDUT](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/Logging/_DUTs/ST_FB_LoggerToRemote.TcDUT)

# ST_FB_LoggerToRemote (STRUCT)

## Class Diagram

```mermaid
classDiagram
    class ST_FB_LoggerToRemote {
        UDINT nId
        STRING(30) sTime
        E_LogSeverity eSeverity
        T_MaxString sInstance
        T_MaxString sPouName
        T_MaxString sDescription
        STRING(50) sPosition
    }

    %% Styling
    classDef structClass fill:#d5e8d4,stroke:#82b366,stroke-width:2px
    class ST_FB_LoggerToRemote:::structClass
```

## Members

| Name | Type | Init | 			Description			 |
| ---- | ---- | ---- | ----------- |
| `nId` |`UDINT`| `` | Sequential log entry ID |
| `sTime` |`STRING(30)`| `` | Time in UTC (100 ns precision) |
| `eSeverity` |[E_LogSeverity](E_LogSeverity-%28DUT%29-GSBF_Common)| `` | Severity of the log entry |
| `sInstance` |`T_MaxString`| `` | Instance that writes the log entry |
| `sPouName` |`T_MaxString`| `` | POU/method/property that writes the log entry |
| `sPosition` |`STRING(50)`| `` | Location in code |
| `sDescription` |`T_MaxString`| `` | Log message/description |

