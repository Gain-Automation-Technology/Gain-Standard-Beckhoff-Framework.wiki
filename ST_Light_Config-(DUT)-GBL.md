[Home](Home) · [Data Types](Data-Types) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/IO/Light/_DUTs/ST_Light_Config.TcDUT](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/IO/Light/_DUTs/ST_Light_Config.TcDUT)

# ST_Light_Config (STRUCT)

## Structure

```mermaid
classDiagram
    class ST_Light_Config {
        ST_DigitalOutput_Config stLight
        TIME tmCfgFlashTimeOn
        TIME tmCfgFlashTimeOff
    }

    %% Styling
    classDef structClass fill:#d5e8d4,stroke:#82b366,stroke-width:2px
    class ST_Light_Config structClass
```

## Members

| Name | Type | Init |
| ---- | ---- | ---- |
| `stLight` |[ST_DigitalOutput_Config](ST_DigitalOutput_Config-%28DUT%29-GBL)| `` |
| `tmCfgFlashTimeOn` |`TIME`| `T#500MS` |
| `tmCfgFlashTimeOff` |`TIME`| `T#500MS` |

