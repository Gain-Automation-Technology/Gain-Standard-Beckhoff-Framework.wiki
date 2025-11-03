
<div style="margin-bottom: 12px;">
	<a href="GBL_HMI-library" style="text-decoration:none;">⬅️ Back to GBL_HMI Library</a>
</div>

[Home](Home) · [Data Types](all-Data-Types) · [GBL_HMI](GBL_HMI-library)

Source: [GBL_HMI/DUTs/ST_Parameter_DINT_Hmi.TcDUT](https://github.com/Gain-Automation-Technology/GBL_HMI/blob/main/GBL_HMI/DUTs/ST_Parameter_DINT_Hmi.TcDUT)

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

