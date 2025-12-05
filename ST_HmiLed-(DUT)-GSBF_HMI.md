
<div style="margin-bottom: 12px;">
	<a href="GSBF_HMI-library" style="text-decoration:none;">⬅️ Back to GSBF_HMI Library</a>
</div>

[Home](Home) · [Data Types](all-Data-Types) · [GSBF_HMI](GSBF_HMI-library)

Source: [GSBF_HMI/POUs/5_Auxiliary/HMI/Hmi_Led/DUTs/ST_HmiLed.TcDUT](https://github.com/Gain-Automation-Technology/GSBF_HMI/blob/main/GSBF_HMI/POUs/5_Auxiliary/HMI/Hmi_Led/DUTs/ST_HmiLed.TcDUT)

# ST_HmiLed (STRUCT)

## Structure

```mermaid
classDiagram
    class ST_HmiLed {
        BYTE nColor
        ST_HmiLedtoHmi stStatus
    }

    %% Styling
    classDef structClass fill:#d5e8d4,stroke:#82b366,stroke-width:2px
    class ST_HmiLed structClass
```

## Members

| Name | Type | Init | 			Description			 |
| ---- | ---- | ---- | ----------- |
| `nColor` |`BYTE`| `` |  |
| `stStatus` |[ST_HmiLedtoHmi](ST_HmiLedtoHmi-%28DUT%29-GSBF_HMI)| `` |  |

## Declaration

```st
TYPE ST_HmiLed :
STRUCT
	nColor		: BYTE;
	stStatus	: ST_HmiLedtoHmi;
END_STRUCT
END_TYPE
```

