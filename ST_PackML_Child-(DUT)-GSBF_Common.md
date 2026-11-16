
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [Data Types](Data-Types) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/PackML/_DUTs/ST_PackML_Child.TcDUT](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/PackML/_DUTs/ST_PackML_Child.TcDUT)

# ST_PackML_Child (STRUCT)

## Class Diagram

```mermaid
classDiagram
    class ST_PackML_Child {
        T_MaxString sInstanceName
        ITF_PackML_Child iftChild
    }

    %% Styling
    classDef structClass fill:#d5e8d4,stroke:#82b366,stroke-width:2px
    class ST_PackML_Child:::structClass
```

## Members

| Name | Type | Init | 			Description			 |
| ---- | ---- | ---- | ----------- |
| `sInstanceName` |`T_MaxString`| `` | Instance name of the child |
| `iftChild` |`ITF_PackML_Child`| `` | Child interface reference |

