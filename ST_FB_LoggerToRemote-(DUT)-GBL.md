
<div style="margin-bottom: 12px;">
	<a href="../" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

[Home](Home) · [Data Types](Data-Types) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/Logging/_DUTs/ST_FB_LoggerToRemote.TcDUT](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/Logging/_DUTs/ST_FB_LoggerToRemote.TcDUT)

# ST_FB_LoggerToRemote (STRUCT)

## Structure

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
    class ST_FB_LoggerToRemote structClass
```

## Members

| Name | Type | Init |
| ---- | ---- | ---- |
| `nId` |`UDINT`| `` |
| `sTime` |`STRING(30)`| `` |
| `eSeverity` |[E_LogSeverity](E_LogSeverity-%28DUT%29-GBL)| `` |
| `sInstance` |`T_MaxString`| `` |
| `sPouName` |`T_MaxString`| `` |
| `sPosition` |`STRING(50)`| `` |
| `sDescription` |`T_MaxString`| `` |

