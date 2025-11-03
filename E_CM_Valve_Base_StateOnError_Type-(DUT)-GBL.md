
<div style="margin-bottom: 12px;">
	<a href="GBL-library" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

[Home](Home) · [Data Types](all-Data-Types) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Valve/CM_Valve_Base/_DUTs/E_CM_Valve_Base_StateOnError_Type.TcDUT](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Valve/CM_Valve_Base/_DUTs/E_CM_Valve_Base_StateOnError_Type.TcDUT)

# E_CM_Valve_Base_StateOnError_Type (ENUM)

## Structure

```mermaid
classDiagram
    class E_CM_Valve_Base_StateOnError_Type {
        &lt;&lt;enumeration&gt;&gt;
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

