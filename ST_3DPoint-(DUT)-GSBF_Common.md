
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [Data Types](all-Data-Types) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/Calc Math Matrix/ST_3DPoint.TcDUT](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/Calc%20Math%20Matrix/ST_3DPoint.TcDUT)

# ST_3DPoint (STRUCT)

## Structure

```mermaid
classDiagram
    class ST_3DPoint {
        LREAL fX
        LREAL fY
        LREAL fZ
    }

    %% Styling
    classDef structClass fill:#d5e8d4,stroke:#82b366,stroke-width:2px
    class ST_3DPoint structClass
```

## Members

| Name | Type | Init | 			Description			 |
| ---- | ---- | ---- | ----------- |
| `fX` |`LREAL`| `` |  |
| `fY` |`LREAL`| `` |  |
| `fZ` |`LREAL`| `` |  |

## Declaration

```st
(* Struct used for matrix calculations*)
TYPE ST_3DPoint :
STRUCT
	fX	:	LREAL;
	fY	:	LREAL;
	fZ	:	LREAL;
END_STRUCT
END_TYPE
```

