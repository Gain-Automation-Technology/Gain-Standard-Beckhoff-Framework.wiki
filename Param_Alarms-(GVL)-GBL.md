[Home](Home) · [GVLs](GVLs) · [GBL](GBL-library)

Source: [GBL/PARAMs/Param_Alarms.TcGVL](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/PARAMs/Param_Alarms.TcGVL)

# Param_Alarms (GVL)

## Parameter Structure

```mermaid
classDiagram
    class Param_Alarms {
        &amp;lt;&amp;lt;GVL Parameters&amp;gt;&amp;gt;
        INT c_nAlarmManager_MaxNrOfResetBtn = 1
        UINT c_nMaxHandlersPerCollector = 50
        UINT c_nMaxChildCollectorsPerCollector = 50
        UINT c_nMaxMessegeLength = 15
        UINT c_nMaxNrOfListEntries = 100
        BOOL c_bTC_EventloggerEnabled = TRUE
    }

    %% Styling
    classDef paramClass fill:#e1f5fe,stroke:#01579b,stroke-width:2px
    class Param_Alarms paramClass
```

## Variables

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `c_nAlarmManager_MaxNrOfResetBtn` |`INT`| `1` | Maximum number of reset buttons available at a alarm manager |
| `c_nMaxHandlersPerCollector` |`UINT`| `50` | Maximum number of alarm handlers allowed to connect to a alarm collector. |
| `c_nMaxChildCollectorsPerCollector` |`UINT`| `50` | Maximum number of child alarm collectors allowed to connect to a parent alarm collector |
| `c_nMaxMessegeLength` |`UINT`| `15` | Maximum length of a messeage text at a alarm handler |
| `c_nMaxNrOfListEntries` |`UINT`| `100` | Alarm list manager: Max number of active alarms for the list(array) length |
| `c_bTC_EventloggerEnabled` |`BOOL`| `TRUE` |  |

