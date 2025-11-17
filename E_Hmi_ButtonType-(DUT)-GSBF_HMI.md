
<div style="margin-bottom: 12px;">
	<a href="GSBF_HMI-library" style="text-decoration:none;">⬅️ Back to GSBF_HMI Library</a>
</div>

[Home](Home) · [Data Types](all-Data-Types) · [GSBF_HMI](GSBF_HMI-library)

Source: [GSBF_HMI/POUs/5_Auxiliary/HMI/Hmi_Button/DUTs/E_Hmi_ButtonType.TcDUT](https://github.com/Gain-Automation-Technology/GSBF_HMI/blob/main/GSBF_HMI/POUs/5_Auxiliary/HMI/Hmi_Button/DUTs/E_Hmi_ButtonType.TcDUT)

# E_Hmi_ButtonType (ENUM)

## Structure

```mermaid
classDiagram
    class E_Hmi_ButtonType {
        <<enumeration>>
        None = 0
        PushButton = 10
        ToggleButton = 20
        Maintained = 30
    }

    %% Styling
    classDef enumClass fill:#fff2cc,stroke:#d6b656,stroke-width:2px
    class E_Hmi_ButtonType enumClass
```

## Members

| Name | Type | Init | 			Description			 |
| ---- | ---- | ---- | ----------- |
| `None` |``| `0` |  |
| `PushButton` |``| `10` |  |
| `ToggleButton` |``| `20` |  |
| `Maintained` |``| `30` |  |

## Declaration

```st
(* Enumeration used for HMI buttons, type of button (Push, Toggle, Maintained) *)
{attribute 'qualified_only'}
{attribute 'strict'}
{attribute 'to_string'}
TYPE E_Hmi_ButtonType :
(
	None 			:= 0,
	PushButton 		:= 10,
	ToggleButton	:= 20,
	Maintained		:= 30
);
END_TYPE
```

