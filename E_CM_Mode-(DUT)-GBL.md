
<div style="margin-bottom: 12px;">
	<a href="GBL-library" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

[Home](Home) · [Data Types](Data-Types) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Base/_DUTs/E_CM_Mode.TcDUT](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Base/_DUTs/E_CM_Mode.TcDUT)

# E_CM_Mode (ENUM)

## Structure

```mermaid
classDiagram
    class E_CM_Mode {
        &lt;&lt;enumeration&gt;&gt;
        CmdIdle
        CmdAuto
        CmdManual
    }

    %% Styling
    classDef enumClass fill:#fff2cc,stroke:#d6b656,stroke-width:2px
    class E_CM_Mode enumClass
```

## Members

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `CmdIdle` |``| `` |  |
| `CmdAuto` |``| `` |  |
| `CmdManual` |``| `` |  |

## Declaration

```st
(* Enum for the mode of the control module (Idle, Auto or Manual) *)
{attribute &#39;qualified_only&#39;}
{attribute &#39;strict&#39;}
{attribute &#39;to_string&#39;}
TYPE E_CM_Mode :
(
	CmdIdle,
	CmdAuto,
	CmdManual
);
END_TYPE
```

