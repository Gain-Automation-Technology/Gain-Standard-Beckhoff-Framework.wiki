
<div style="margin-bottom: 12px;">
	<a href="GSBF_HMI-library" style="text-decoration:none;">⬅️ Back to GSBF_HMI Library</a>
</div>

[Home](Home) · [Data Types](all-Data-Types) · [GSBF_HMI](GSBF_HMI-library)

Source: [GSBF_HMI/DUTs/ST_Parameter_REAL_Hmi.TcDUT](https://github.com/Gain-Automation-Technology/GSBF_HMI/blob/main/GSBF_HMI/DUTs/ST_Parameter_REAL_Hmi.TcDUT)

# ST_Parameter_REAL_Hmi (STRUCT)

## Structure

```mermaid
classDiagram
    class ST_Parameter_REAL_Hmi {
        REAL fValue
        REAL fMinValue
        REAL fMaxValue
    }

    %% Styling
    classDef structClass fill:#d5e8d4,stroke:#82b366,stroke-width:2px
    class ST_Parameter_REAL_Hmi structClass
```

## Members

| Name | Type | Init | 			Description			 |
| ---- | ---- | ---- | ----------- |
| `fValue` |`REAL`| `` | / value of the parameter |
| `fMinValue` |`REAL`| `` | / limits of the parameter |
| `fMaxValue` |`REAL`| `` |  |

## Declaration

```st
TYPE ST_Parameter_REAL_Hmi :
STRUCT
	/// value of the parameter	
	fValue		: REAL;
	/// limits of the parameter	
	fMinValue		: REAL;
	fMaxValue		: REAL;
END_STRUCT
END_TYPE
```

