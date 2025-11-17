
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [Data Types](all-Data-Types) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/PackML/_DUTs/ST_PackML_Config.TcDUT](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/PackML/_DUTs/ST_PackML_Config.TcDUT)

# ST_PackML_Config (STRUCT)

## Structure

```mermaid
classDiagram
    class ST_PackML_Config {
        BOOL bEnabled
    }

    %% Styling
    classDef structClass fill:#d5e8d4,stroke:#82b366,stroke-width:2px
    class ST_PackML_Config structClass
```

## Members

| Name | Type | Init | 			Description			 |
| ---- | ---- | ---- | ----------- |
| `bEnabled` |`BOOL`| `TRUE` | Enable PackML. |

## Declaration

```st
TYPE ST_PackML_Config :
STRUCT
	bEnabled			: BOOL := TRUE;	// Enable PackML.	
END_STRUCT
END_TYPE
```

