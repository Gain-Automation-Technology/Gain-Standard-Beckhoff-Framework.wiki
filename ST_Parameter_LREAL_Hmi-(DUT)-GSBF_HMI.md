
<div style="margin-bottom: 12px;">
	<a href="GSBF_HMI-library" style="text-decoration:none;">⬅️ Back to GSBF_HMI Library</a>
</div>

[Home](Home) · [Data Types](all-Data-Types) · [GSBF_HMI](GSBF_HMI-library)

Source: [GSBF_HMI/DUTs/ST_Parameter_LREAL_Hmi.TcDUT](https://github.com/Gain-Automation-Technology/GSBF_HMI/blob/main/GSBF_HMI/DUTs/ST_Parameter_LREAL_Hmi.TcDUT)

# ST_Parameter_LREAL_Hmi (STRUCT)

## Structure

```mermaid
classDiagram
    class ST_Parameter_LREAL_Hmi {
        LREAL fValue
        LREAL fMinValue
        LREAL fMaxValue
    }

    %% Styling
    classDef structClass fill:#d5e8d4,stroke:#82b366,stroke-width:2px
    class ST_Parameter_LREAL_Hmi structClass
```

## Members

| Name | Type | Init | 			Description			 |
| ---- | ---- | ---- | ----------- |
| `fValue` |`LREAL`| `` | / value of the parameter |
| `fMinValue` |`LREAL`| `` | / limits of the parameter |
| `fMaxValue` |`LREAL`| `` |  |

## Declaration

```st
TYPE ST_Parameter_LREAL_Hmi :
STRUCT
	/// value of the parameter	
	fValue		: LREAL;
	/// limits of the parameter
	fMinValue		: LREAL;
	fMaxValue		: LREAL;
END_STRUCT
END_TYPE
```

