[Home](Home) · [Data Types](Data-Types) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/IO/_DUTs/ST_Analog_Config.TcDUT](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/IO/_DUTs/ST_Analog_Config.TcDUT)

# ST_Analog_Config (STRUCT)

## Structure

```mermaid
classDiagram
    class ST_Analog_Config {
        LREAL fInMin
        LREAL fInMax
        LREAL fOutMin
        LREAL fOutMax
        BOOL bLimitValToMinMax
    }

    %% Styling
    classDef structClass fill:#d5e8d4,stroke:#82b366,stroke-width:2px
    class ST_Analog_Config structClass
```

## Members

| Name | Type | Init |
| ---- | ---- | ---- |
| `fInMin` |`LREAL`| `0` |
| `fInMax` |`LREAL`| `32767` |
| `fOutMin` |`LREAL`| `0` |
| `fOutMax` |`LREAL`| `32767` |
| `bLimitValToMinMax` |`BOOL`| `TRUE` |

