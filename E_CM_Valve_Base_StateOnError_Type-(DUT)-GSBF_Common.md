
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [Data Types](all-Data-Types) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/4_Control_Modules/Valve/CM_Valve_Base/_DUTs/E_CM_Valve_Base_StateOnError_Type.TcDUT](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Valve/CM_Valve_Base/_DUTs/E_CM_Valve_Base_StateOnError_Type.TcDUT)

# E_CM_Valve_Base_StateOnError_Type (ENUM)

## Structure

```mermaid
classDiagram
    class E_CM_Valve_Base_StateOnError_Type {
        <<enumeration>>
        OPEN
        CLOSE
        RELEASE
        HOLD
    }

    %% Styling
    classDef enumClass fill:#fff2cc,stroke:#d6b656,stroke-width:2px
    class E_CM_Valve_Base_StateOnError_Type enumClass
```

## Members

| Name | Type | Init | 			Description			 |
| ---- | ---- | ---- | ----------- |
| `OPEN` |``| `` |  |
| `CLOSE` |``| `` |  |
| `RELEASE` |``| `` |  |
| `HOLD` |``| `` |  |

## Declaration

```st
(* Enum for CM_Valve_Base *)
{attribute 'qualified_only'}
TYPE E_CM_Valve_Base_StateOnError_Type :
(
	OPEN,
	CLOSE,
	RELEASE,
	HOLD
);
END_TYPE
```

