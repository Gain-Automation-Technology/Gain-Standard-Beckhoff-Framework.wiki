[Home](Home) · [Data Types](Data-Types) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Valve/CM_Valve/_DUTs/ST_CM_Valve_Statistics.TcDUT](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Valve/CM_Valve/_DUTs/ST_CM_Valve_Statistics.TcDUT)

# ST_CM_Valve_Statistics (STRUCT)

## Structure

```mermaid
classDiagram
    class ST_CM_Valve_Statistics {
        UDINT nCntOn
        UDINT nCntOff
        UDINT nCntRelease
        UDINT nCntFailure
        TIME tmMoveOnTime
        TIME tmMoveOffTime
    }

    %% Styling
    classDef structClass fill:#d5e8d4,stroke:#82b366,stroke-width:2px
    class ST_CM_Valve_Statistics structClass
```

## Members

| Name | Type | Init |
| ---- | ---- | ---- |
| `nCntOn` |`UDINT`| `0` |
| `nCntOff` |`UDINT`| `0` |
| `nCntRelease` |`UDINT`| `0` |
| `nCntFailure` |`UDINT`| `0` |
| `tmMoveOnTime` |`TIME`| `` |
| `tmMoveOffTime` |`TIME`| `` |

