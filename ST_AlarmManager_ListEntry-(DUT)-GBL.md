[Home](Home) · [Data Types](Data-Types) · [GBL](GBL-library)

Source: [GBL/POUs/1_Management_Layer/AlarmManagement/AlarmManager/_DUTs/ST_AlarmManager_ListEntry.TcDUT](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/1_Management_Layer/AlarmManagement/AlarmManager/_DUTs/ST_AlarmManager_ListEntry.TcDUT)

# ST_AlarmManager_ListEntry (STRUCT)

## Structure

```mermaid
classDiagram
    class ST_AlarmManager_ListEntry {
        STRING sAlarmTextTranslated
        T_MaxString sInstancePath
        UDINT nCfgIDnr
        ULINT nActivationTime
        E_Alarm_Severity eCfgSeverity
        E_Alarm_Actions eCfgAction
        BOOL bStaResettable
        ITF_AlarmHandler itfAlarmHandler
    }

    %% Styling
    classDef structClass fill:#d5e8d4,stroke:#82b366,stroke-width:2px
    class ST_AlarmManager_ListEntry structClass
```

## Members

| Name | Type | Init |
| ---- | ---- | ---- |
| `sAlarmTextTranslated` |`STRING`| `` |
| `sInstancePath` |`T_MaxString`| `` |
| `nCfgIDnr` |`UDINT`| `` |
| `nActivationTime` |`ULINT`| `` |
| `eCfgSeverity` |[E_Alarm_Severity](E_Alarm_Severity-%28DUT%29-GBL)| `` |
| `eCfgAction` |[E_Alarm_Actions](E_Alarm_Actions-%28DUT%29-GBL)| `` |
| `bStaResettable` |`BOOL`| `` |
| `itfAlarmHandler` |`ITF_AlarmHandler`| `` |

