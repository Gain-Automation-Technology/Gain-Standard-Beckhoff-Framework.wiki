[Home](Home) · [Data Types](Data-Types) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/IO/DigitalInput/_DUTs/ST_DigitalInput_Config.TcDUT](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/IO/DigitalInput/_DUTs/ST_DigitalInput_Config.TcDUT)

# ST_DigitalInput_Config (STRUCT)

## Structure

```mermaid
classDiagram
    class ST_DigitalInput_Config {
        BOOL bCfgInvert
        TIME tmOnDelay
        TIME tmOffDelay
    }

    %% Styling
    classDef structClass fill:#d5e8d4,stroke:#82b366,stroke-width:2px
    class ST_DigitalInput_Config structClass
```

## Members

| Name | Type | Init |
| ---- | ---- | ---- |
| `bCfgInvert` |`BOOL`| `FALSE` |
| `tmOnDelay` |`TIME`| `T#0MS` |
| `tmOffDelay` |`TIME`| `T#0MS` |

