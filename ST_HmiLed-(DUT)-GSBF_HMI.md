
<div style="margin-bottom: 12px;">
	<a href="GSBF_HMI-library" style="text-decoration:none;">⬅️ Back to GSBF_HMI Library</a>
</div>

[Home](Home) · [Data Types](Data-Types) · [GSBF_HMI](GSBF_HMI-library)

Source: [GSBF_HMI/POUs/5_Auxiliary/HMI/Hmi_Led/DUTs/ST_HmiLed.TcDUT](https://github.com/Gain-Automation-Technology/GSBF_HMI/blob/main/GSBF_HMI/POUs/5_Auxiliary/HMI/Hmi_Led/DUTs/ST_HmiLed.TcDUT)

# ST_HmiLed (STRUCT)

## Class Diagram

```mermaid
classDiagram
    class ST_HmiLed {
        BOOL bEnable
        BOOL bInvisible
        BOOL bActive
        BYTE nColor
    }

    %% Styling
    classDef structClass fill:#d5e8d4,stroke:#82b366,stroke-width:2px
    class ST_HmiLed:::structClass
```

## Members

| Name | Type | Init | 			Description			 |
| ---- | ---- | ---- | ----------- |
| `bEnable` |`BOOL`| `` | Status indicators |
| `bInvisible` |`BOOL`| `` |  |
| `bActive` |`BOOL`| `` |  |
| `nColor` |`BYTE`| `` | Active color (dynamic) |

