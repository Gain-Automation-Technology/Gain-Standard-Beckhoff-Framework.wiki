
<div style="margin-bottom: 12px;">
	<a href="GSBF_HMI-library" style="text-decoration:none;">⬅️ Back to GSBF_HMI Library</a>
</div>

[Home](Home) · [Data Types](all-Data-Types) · [GSBF_HMI](GSBF_HMI-library)

Source: [GSBF_HMI/POUs/5_Auxiliary/HMI/Hmi_Led/DUTs/ST_HmiLedStatus.TcDUT](https://github.com/Gain-Automation-Technology/GSBF_HMI/blob/main/GSBF_HMI/POUs/5_Auxiliary/HMI/Hmi_Led/DUTs/ST_HmiLedStatus.TcDUT)

# ST_HmiLedStatus (STRUCT)

## Structure

```mermaid
classDiagram
    class ST_HmiLedStatus {
        BIT bEnable
        BIT bInvisible
        BIT bSpare02
        BIT bSpare03
        BIT bSpare04
        BIT bSpare05
        BIT bSpare06
        BIT bSpare07
    }

    %% Styling
    classDef structClass fill:#d5e8d4,stroke:#82b366,stroke-width:2px
    class ST_HmiLedStatus structClass
```

## Members

| Name | Type | Init | 			Description			 |
| ---- | ---- | ---- | ----------- |
| `bEnable` |`BIT`| `` |  |
| `bInvisible` |`BIT`| `` |  |
| `bSpare02` |`BIT`| `` |  |
| `bSpare03` |`BIT`| `` |  |
| `bSpare04` |`BIT`| `` |  |
| `bSpare05` |`BIT`| `` |  |
| `bSpare06` |`BIT`| `` |  |
| `bSpare07` |`BIT`| `` |  |

## Declaration

```st
TYPE ST_HmiLedStatus :
STRUCT
	bEnable		: BIT;
	bInvisible	: BIT;
	bSpare02	: BIT;
	bSpare03	: BIT;
	bSpare04	: BIT;
	bSpare05	: BIT;
	bSpare06	: BIT;	
	bSpare07	: BIT;	
END_STRUCT
END_TYPE
```

