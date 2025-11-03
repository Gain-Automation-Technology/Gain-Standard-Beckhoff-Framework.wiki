
<div style="margin-bottom: 12px;">
	<a href="GBL-library" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

[Home](Home) · [Data Types](all-Data-Types) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/PackML/_DUTs/ST_PackML_Child.TcDUT](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/PackML/_DUTs/ST_PackML_Child.TcDUT)

# ST_PackML_Child (STRUCT)

## Structure

```mermaid
classDiagram
    class ST_PackML_Child {
        T_MaxString sInstanceName
        ITF_PackML_Child iftChild
    }

    %% Styling
    classDef structClass fill:#d5e8d4,stroke:#82b366,stroke-width:2px
    class ST_PackML_Child structClass
```

## Members

| Name | Type | Init | 			Description			 |
| ---- | ---- | ---- | ----------- |
| `sInstanceName` |`T_MaxString`| `` |  |
| `iftChild` |`ITF_PackML_Child`| `` |  |

## Declaration

```st
TYPE ST_PackML_Child :
STRUCT
	sInstanceName	: T_MaxString;
	iftChild		: ITF_PackML_Child;
END_STRUCT
END_TYPE
```

