[Home](Home) · [Data Types](Data-Types) · [GBL_HMI](GBL_HMI-library)

Source: [GBL_HMI/POUs/1_Management_Layer/AlarmManagement/DUTs/ST_Cfg_Alarm.TcDUT](https://github.com/Gain-Automation-Technology/GBL_HMI/blob/main/GBL_HMI/POUs/1_Management_Layer/AlarmManagement/DUTs/ST_Cfg_Alarm.TcDUT)

# ST_Cfg_Alarm (STRUCT)

## Structure

```mermaid
classDiagram
    class ST_Cfg_Alarm {
        BOOL bCfgAutoReset
        E_Alarm_Severity eCfgSeverity
        T_MaxString sCfgInstancename
        INT nCfgLocation
    }

    %% Styling
    classDef structClass fill:#d5e8d4,stroke:#82b366,stroke-width:2px
    class ST_Cfg_Alarm structClass
```

## Members

| Name | Type | Init |
| ---- | ---- | ---- |
| `bCfgAutoReset` |`BOOL`| `` |
| `eCfgSeverity` |`E_Alarm_Severity`| `` |
| `sCfgInstancename` |`T_MaxString`| `` |
| `nCfgLocation` |`INT`| `0` |

