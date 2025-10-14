[Home](Home) · [Data Types](Data-Types) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/StackLight/_DUTs/ST_StackLightsWithHorn_Config.TcDUT](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/StackLight/_DUTs/ST_StackLightsWithHorn_Config.TcDUT)

# ST_StackLightsWithHorn_Config (STRUCT)

## Structure

```mermaid
classDiagram
    class ST_StackLightsWithHorn_Config {
        ST_DigitalOutput_Config stDoStackLight_Red
        ST_DigitalOutput_Config stDoStackLight_Orange
        ST_DigitalOutput_Config stDoStackLight_Blue
        ST_DigitalOutput_Config stDoStackLight_Green
        ST_DigitalOutput_Config stDoStackLight_White
        ST_DigitalOutput_Config stDoHorn
        TIME tmStackLight_FlashTime
    }

    %% Styling
    classDef structClass fill:#d5e8d4,stroke:#82b366,stroke-width:2px
    class ST_StackLightsWithHorn_Config structClass
```

## Members

| Name | Type | Init |
| ---- | ---- | ---- |
| `stDoStackLight_Red` |[ST_DigitalOutput_Config](ST_DigitalOutput_Config-%28DUT%29-GBL)| `` |
| `stDoStackLight_Orange` |[ST_DigitalOutput_Config](ST_DigitalOutput_Config-%28DUT%29-GBL)| `` |
| `stDoStackLight_Blue` |[ST_DigitalOutput_Config](ST_DigitalOutput_Config-%28DUT%29-GBL)| `` |
| `stDoStackLight_Green` |[ST_DigitalOutput_Config](ST_DigitalOutput_Config-%28DUT%29-GBL)| `` |
| `stDoStackLight_White` |[ST_DigitalOutput_Config](ST_DigitalOutput_Config-%28DUT%29-GBL)| `` |
| `stDoHorn` |[ST_DigitalOutput_Config](ST_DigitalOutput_Config-%28DUT%29-GBL)| `` |
| `tmStackLight_FlashTime` |`TIME`| `T#500MS` |

