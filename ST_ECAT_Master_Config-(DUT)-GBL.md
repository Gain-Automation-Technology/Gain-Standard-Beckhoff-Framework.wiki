[Home](Home) · [Data Types](Data-Types) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/Ethercat/EtherCat_Master/DUTs/ST_ECAT_Master_Config.TcDUT](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/Ethercat/EtherCat_Master/DUTs/ST_ECAT_Master_Config.TcDUT)

# ST_ECAT_Master_Config (STRUCT)

## Structure

```mermaid
classDiagram
    class ST_ECAT_Master_Config {
        ST_AlarmHandler_Config stAlmECatMaster
    }

    %% Styling
    classDef structClass fill:#d5e8d4,stroke:#82b366,stroke-width:2px
    class ST_ECAT_Master_Config structClass
```

## Members

| Name | Type | Init |
| ---- | ---- | ---- |
| `stAlmECatMaster` |[ST_AlarmHandler_Config](ST_AlarmHandler_Config-%28DUT%29-GBL)| `(nIDnr := 1, stEventEntry := TC_EVENTS.ec_GBL_Alarms.FB_EtherCat_Master_AlmECatMaster)` |

