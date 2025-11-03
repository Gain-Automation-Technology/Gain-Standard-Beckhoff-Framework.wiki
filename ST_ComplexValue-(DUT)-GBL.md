
<div style="margin-bottom: 12px;">
	<a href="GBL-library" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

[Home](Home) · [Data Types](all-Data-Types) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/Calc Math/_DUTs/ST_ComplexValue.TcDUT](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/Calc%20Math/_DUTs/ST_ComplexValue.TcDUT)

# ST_ComplexValue (STRUCT)

## Structure

```mermaid
classDiagram
    class ST_ComplexValue {
        LREAL fr
        LREAL fi
        BOOL bValid
    }

    %% Styling
    classDef structClass fill:#d5e8d4,stroke:#82b366,stroke-width:2px
    class ST_ComplexValue structClass
```

## Members

| Name | Type | Init | 			Description			 |
| ---- | ---- | ---- | ----------- |
| `fr` |`LREAL`| `` | Real part first result |
| `fi` |`LREAL`| `` | Imaginair part first result |
| `bValid` |`BOOL`| `` | Value is valid |

## Declaration

```st
(* STRUCT used for complex values. *)
TYPE ST_ComplexValue :
STRUCT
	fr		: LREAL;	// Real part first result
	fi 		: LREAL;	// Imaginair part first result
	bValid	: BOOL;		// Value is valid
END_STRUCT
END_TYPE
```

