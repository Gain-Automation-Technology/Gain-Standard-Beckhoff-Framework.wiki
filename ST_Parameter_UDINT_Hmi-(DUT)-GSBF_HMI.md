
<div style="margin-bottom: 12px;">
	<a href="GSBF_HMI-library" style="text-decoration:none;">⬅️ Back to GSBF_HMI Library</a>
</div>

[Home](Home) · [Data Types](all-Data-Types) · [GSBF_HMI](GSBF_HMI-library)

Source: [GSBF_HMI/DUTs/ST_Parameter_UDINT_Hmi.TcDUT](https://github.com/Gain-Automation-Technology/GSBF_HMI/blob/main/GSBF_HMI/DUTs/ST_Parameter_UDINT_Hmi.TcDUT)

# ST_Parameter_UDINT_Hmi (STRUCT)

## Structure

```mermaid
classDiagram
    class ST_Parameter_UDINT_Hmi {
        UDINT nValue
        UDINT nMinValue
        UDINT nMaxValue
    }

    %% Styling
    classDef structClass fill:#d5e8d4,stroke:#82b366,stroke-width:2px
    class ST_Parameter_UDINT_Hmi structClass
```

## Members

| Name | Type | Init | 			Description			 |
| ---- | ---- | ---- | ----------- |
| `nValue` |`UDINT`| `` | / value of the parameter |
| `nMinValue` |`UDINT`| `` | / limits of the parameter |
| `nMaxValue` |`UDINT`| `` |  |

## Declaration

```st
TYPE ST_Parameter_UDINT_Hmi :
STRUCT
	/// value of the parameter	
	nValue		: UDINT;
	/// limits of the parameter
	nMinValue		: UDINT;
	nMaxValue		: UDINT;
END_STRUCT
END_TYPE
```

