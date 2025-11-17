
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [Data Types](all-Data-Types) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/4_Control_Modules/Base/_DUTs/E_CM_Mode.TcDUT](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Base/_DUTs/E_CM_Mode.TcDUT)

# E_CM_Mode (ENUM)

## Structure

```mermaid
classDiagram
    class E_CM_Mode {
        <<enumeration>>
        CmdIdle
        CmdAuto
        CmdManual
    }

    %% Styling
    classDef enumClass fill:#fff2cc,stroke:#d6b656,stroke-width:2px
    class E_CM_Mode enumClass
```

## Members

| Name | Type | Init | 			Description			 |
| ---- | ---- | ---- | ----------- |
| `CmdIdle` |``| `` |  |
| `CmdAuto` |``| `` |  |
| `CmdManual` |``| `` |  |

## Declaration

```st
(* Enum for the mode of the control module (Idle, Auto or Manual) *)
{attribute 'qualified_only'}
{attribute 'strict'}
{attribute 'to_string'}
TYPE E_CM_Mode :
(
	CmdIdle,
	CmdAuto,
	CmdManual
);
END_TYPE
```

