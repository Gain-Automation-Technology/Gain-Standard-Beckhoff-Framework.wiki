[Home](Home) · [Data Types](Data-Types) · [GBL](GBL-library)

Source: [GBL/POUs/1_Management_Layer/AlarmManagement/AlarmHandler/_DUTs/ST_AlarmHandler_Config.TcDUT](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/1_Management_Layer/AlarmManagement/AlarmHandler/_DUTs/ST_AlarmHandler_Config.TcDUT)

# ST_AlarmHandler_Config (STRUCT)

## Structure

```mermaid
classDiagram
    class ST_AlarmHandler_Config {
        BOOL bEnable
        BOOL bAutoReset
        TIME tmDelay
        E_Alarm_Severity eSeverity
        E_Alarm_Actions eAction
        UDINT nIDnr
        Tc3_EventLogger.TcEventEntry stEventEntry
    }

    %% Styling
    classDef structClass fill:#d5e8d4,stroke:#82b366,stroke-width:2px
    class ST_AlarmHandler_Config structClass
```

## Members

| Name | Type | Init |
| ---- | ---- | ---- |
| `bEnable` |`BOOL`| `TRUE` |
| `tmDelay` |`TIME`| `T#0MS` |
| `eSeverity` |[E_Alarm_Severity](E_Alarm_Severity-%28DUT%29-GBL)| `E_Alarm_Severity.Fatal` |
| `eAction` |[E_Alarm_Actions](E_Alarm_Actions-%28DUT%29-GBL)| `E_Alarm_Actions.Abort` |
| `bAutoReset` |`BOOL`| `FALSE` |
| `nIDnr` |`UDINT`| `` |
| `stEventEntry` |`Tc3_EventLogger.TcEventEntry`| `` |

