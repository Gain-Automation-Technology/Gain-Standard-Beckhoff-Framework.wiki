
<div style="margin-bottom: 12px;">
	<a href="GSBF_HMI-library" style="text-decoration:none;">⬅️ Back to GSBF_HMI Library</a>
</div>

[Home](Home) · [Data Types](all-Data-Types) · [GSBF_HMI](GSBF_HMI-library)

Source: [GSBF_HMI/DUTs/ST_Parameter_DINT_Hmi.TcDUT](https://github.com/Gain-Automation-Technology/GSBF_HMI/blob/main/GSBF_HMI/DUTs/ST_Parameter_DINT_Hmi.TcDUT)

# ST_Parameter_DINT_Hmi (STRUCT)

## Structure

```mermaid
classDiagram
    class ST_Parameter_DINT_Hmi {
        DINT nValue
        DINT nMinValue
        DINT nMaxValue
    }

    %% Styling
    classDef structClass fill:#d5e8d4,stroke:#82b366,stroke-width:2px
    class ST_Parameter_DINT_Hmi structClass
```

## Members

| Name | Type | Init | 			Description			 |
| ---- | ---- | ---- | ----------- |
| `nValue` |`DINT`| `` | / value of the parameter |
| `nMinValue` |`DINT`| `` | / limits of the parameter |
| `nMaxValue` |`DINT`| `` |  |

## Declaration

```st
TYPE ST_Parameter_DINT_Hmi :
STRUCT
	/// value of the parameter	
	nValue		: DINT;
	/// limits of the parameter
	nMinValue		: DINT;
	nMaxValue		: DINT;
END_STRUCT
END_TYPE
```

