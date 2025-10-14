[Home](Home) · [Data Types](Data-Types) · [GBL_XTS](GBL_XTS-library)

Source: [GBL_XTS/POUs/5_Auxiliary/XTS/XTS_Environment/DUTs/ST_FB_XTS_Environment_Config.TcDUT](https://github.com/Gain-Automation-Technology/GBL_XTS/blob/main/GBL_XTS/POUs/5_Auxiliary/XTS/XTS_Environment/DUTs/ST_FB_XTS_Environment_Config.TcDUT)

# ST_FB_XTS_Environment_Config (ALIAS)

## Structure

```mermaid
classDiagram
    class ST_FB_XTS_Environment_Config {
        ST_AlarmCollector_Config stAlarmCollector
        ST_AlarmHandler_Config stAlmMoverDetectionFailed
        ST_AlarmHandler_Config stAlmNotAllMoverPositionsValid
        ST_AlarmHandler_Config stAlmExpectedAndDetectedMoversNotEqual
        ST_AlarmHandler_Config stAlmDCLinkVoltageNotOk
        ST_AlarmHandler_Config stAlmDriveStatus
    }

    %% Styling
    classDef structClass fill:#d5e8d4,stroke:#82b366,stroke-width:2px
    class ST_FB_XTS_Environment_Config structClass
```

## Members

| Name | Type | Init |
| ---- | ---- | ---- |
| `stAlarmCollector` |`ST_AlarmCollector_Config`| `` |
| `stAlmMoverDetectionFailed` |`ST_AlarmHandler_Config`| `(nIDnr := 1)` |
| `stAlmNotAllMoverPositionsValid` |`ST_AlarmHandler_Config`| `(nIDnr := 2)` |
| `stAlmExpectedAndDetectedMoversNotEqual` |`ST_AlarmHandler_Config`| `(nIDnr := 3)` |
| `stAlmDCLinkVoltageNotOk` |`ST_AlarmHandler_Config`| `(nIDnr := 4)` |
| `stAlmDriveStatus` |`ST_AlarmHandler_Config`| `(nIDnr := 5)` |

