
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [Data Types](all-Data-Types) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/PackML/_DUTs/ST_PackML_Command.TcDUT](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/PackML/_DUTs/ST_PackML_Command.TcDUT)

# ST_PackML_Command (STRUCT)

## Structure

```mermaid
classDiagram
    class ST_PackML_Command {
        E_PackML_Mode eReqMode
        E_PackML_CntrlCmd eCntrlCmd
    }

    %% Styling
    classDef structClass fill:#d5e8d4,stroke:#82b366,stroke-width:2px
    class ST_PackML_Command structClass
```

## Members

| Name | Type | Init | 			Description			 |
| ---- | ---- | ---- | ----------- |
| `eReqMode` |[E_PackML_Mode](E_PackML_Mode-%28DUT%29-GSBF_Common)| `E_PackML_Mode.Undefined` |  |
| `eCntrlCmd` |[E_PackML_CntrlCmd](E_PackML_CntrlCmd-%28DUT%29-GSBF_Common)| `E_PackML_CntrlCmd.Undefined` |  |

## Declaration

```st
TYPE ST_PackML_Command :
STRUCT
	eReqMode				: E_PackML_Mode := E_PackML_Mode.Undefined;
	eCntrlCmd				: E_PackML_CntrlCmd := E_PackML_CntrlCmd.Undefined;
END_STRUCT
END_TYPE
```

