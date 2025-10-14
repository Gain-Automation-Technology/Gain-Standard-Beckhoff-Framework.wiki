[Home](Home) · [Data Types](Data-Types) · [GBL](GBL-library)

Source: [GBL/POUs/1_Management_Layer/AlarmManagement/AlarmCollector/_DUTs/ST_AlarmCollector_Config.TcDUT](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/1_Management_Layer/AlarmManagement/AlarmCollector/_DUTs/ST_AlarmCollector_Config.TcDUT)

# ST_AlarmCollector_Config (STRUCT)

## Structure

```mermaid
classDiagram
    class ST_AlarmCollector_Config {
        E_Alarm_Actions eSubstituteActionForPackML_Stop
        E_Alarm_Actions eSubstituteActionForPackML_Abort
        E_Alarm_Actions eSubstituteActionForPackML_Suspend
        E_Alarm_Actions eSubstituteActionForPackML_Hold
        E_Alarm_Actions eSubstituteActionForPackML_NoAction
    }

    %% Styling
    classDef structClass fill:#d5e8d4,stroke:#82b366,stroke-width:2px
    class ST_AlarmCollector_Config structClass
```

## Members

| Name | Type | Init |
| ---- | ---- | ---- |
| `eSubstituteActionForPackML_Stop` |[E_Alarm_Actions](E_Alarm_Actions-%28DUT%29-GBL)| `E_Alarm_Actions.Stop` |
| `eSubstituteActionForPackML_Abort` |[E_Alarm_Actions](E_Alarm_Actions-%28DUT%29-GBL)| `E_Alarm_Actions.Abort` |
| `eSubstituteActionForPackML_Suspend` |[E_Alarm_Actions](E_Alarm_Actions-%28DUT%29-GBL)| `E_Alarm_Actions.Suspend` |
| `eSubstituteActionForPackML_Hold` |[E_Alarm_Actions](E_Alarm_Actions-%28DUT%29-GBL)| `E_Alarm_Actions.Hold` |
| `eSubstituteActionForPackML_NoAction` |[E_Alarm_Actions](E_Alarm_Actions-%28DUT%29-GBL)| `E_Alarm_Actions.NoAction` |

