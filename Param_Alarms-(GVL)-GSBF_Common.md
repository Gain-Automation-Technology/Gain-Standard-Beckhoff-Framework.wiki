
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [GVLs](GVLs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/PARAMs/Param_Alarms.TcGVL](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/PARAMs/Param_Alarms.TcGVL)

# Param_Alarms (GVL)

## Class Diagram

```mermaid
classDiagram
    class Param_Alarms {
        <<GVL Parameters>>
        UINT c_nMaxHandlersPerCollector = 50
        UINT c_nMaxChildCollectorsPerCollector = 50
        UINT c_nMaxNrOfListEntries = 100
        UINT c_nMaxNumberHandlerExtentions = 5
        UINT c_nMaxMessageLength = 30
        UINT c_nMaxParentStackTrace = 10
        UINT c_nMaxSizeJsonAttribute = 1023
        UINT c_nVerboseStart = 10
        UINT c_nVerboseEnd = 19
        UINT c_nInfoStart = 20
        UINT c_nInfoEnd = 29
        UINT c_nWarningStart = 30
        UINT c_nWarningEnd = 39
        UINT c_nErrorStart = 40
        UINT c_nErrorEnd = 49
        UINT c_nCriticalStart = 50
        UINT c_nCriticalEnd = 59
        UINT c_nMaxValueOfSeverity = c_nCriticalEnd
        ARRAY[1..10] OF STRING[10] c_saCharBetweenEventEntryArguments = [' ',' ',' ',' ',' ',' ',' ',' ',' ',' ']
        BOOL c_bForwardResetToChildCollectors = TRUE
    }

    %% Styling
    classDef paramClass fill:#e1f5fe,stroke:#01579b,stroke-width:2px
    class Param_Alarms:::paramClass
```

## Variables


| Name | Type | Init | Description | Used By |
| ---- | ---- | ---- | ----------- | ------- |
| `c_nMaxHandlersPerCollector` |`UINT`| `50` | Maximum number of alarm handlers allowed to connect to a alarm collector. |FB_AlarmCollector|
| `c_nMaxChildCollectorsPerCollector` |`UINT`| `50` | Maximum number of child alarm collectors allowed to connect to a parent alarm collector |FB_AlarmCollector|
| `c_nMaxNrOfListEntries` |`UINT`| `100` | Alarm list manager: Max number of active alarms for the list(array) length |FB_AlarmCollector|
| `c_nMaxNumberHandlerExtentions` |`UINT`| `5` | Maximum number of extentions that can be added to an alarmhandler |FB_AlarmHandler|
| `c_nMaxMessageLength` |`UINT`| `30` | Maximum length of a message text at a alarm handler |FB_AlarmHandler|
| `c_nMaxParentStackTrace` |`UINT`| `10` |  |FB_AlarmHandler|
| `c_nMaxSizeJsonAttribute` |`UINT`| `1023` |  |FB_AlarmHandler, FB_LoggerToTcEvent|
| `c_nVerboseStart` |`UINT`| `10` | Start number verbrose alarms |FB_AlarmHandler, E_Alarm_Severity|
| `c_nVerboseEnd` |`UINT`| `19` | End number verbrose alarms |FB_AlarmHandler|
| `c_nInfoStart` |`UINT`| `20` | Start number Info alarms |FB_AlarmHandler, E_Alarm_Severity|
| `c_nInfoEnd` |`UINT`| `29` | End number Info alarms |FB_AlarmHandler|
| `c_nWarningStart` |`UINT`| `30` | Start number Warning alarms |FB_AlarmHandler, E_Alarm_Severity|
| `c_nWarningEnd` |`UINT`| `39` | End number Warning alarms |FB_AlarmHandler|
| `c_nErrorStart` |`UINT`| `40` | Start number Error alarms |FB_AlarmHandler, E_Alarm_Severity|
| `c_nErrorEnd` |`UINT`| `49` | End number Error alarms |FB_AlarmHandler|
| `c_nCriticalStart` |`UINT`| `50` | Start number Critical alarms |FB_AlarmHandler, E_Alarm_Severity|
| `c_nCriticalEnd` |`UINT`| `59` | End number Critical alarms |FB_AlarmHandler|
| `c_nMaxValueOfSeverity` |`UINT`| `c_nCriticalEnd` |  |-|
| `c_saCharBetweenEventEntryArguments` |`ARRAY[1..10] OF STRING[10]`| `[' ',' ',' ',' ',' ',' ',' ',' ',' ',' ']` | Character placed between event entry arguments |FB_AlarmHandler|
| `c_bForwardResetToChildCollectors` |`BOOL`| `TRUE` | Reset also all child collectors when i_bReqReset is set |FB_AlarmCollector|

