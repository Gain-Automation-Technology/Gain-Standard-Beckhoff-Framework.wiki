
<div style="margin-bottom: 12px;">
	<a href="../" style="text-decoration:none;">⬅️ Back to GBL_HMI Library</a>
</div>

[Home](Home) · [Data Types](Data-Types) · [GBL_HMI](GBL_HMI-library)

Source: [GBL_HMI/POUs/5_Auxiliary/HMI/Hmi_Button/DUTs/E_Hmi_ButtonType.TcDUT](https://github.com/Gain-Automation-Technology/GBL_HMI/blob/main/GBL_HMI/POUs/5_Auxiliary/HMI/Hmi_Button/DUTs/E_Hmi_ButtonType.TcDUT)

# E_Hmi_ButtonType (ENUM)

## Members

| Name | Type | Init |
| ---- | ---- | ---- |
| `None` |``| `0` |
| `PushButton` |``| `10` |
| `ToggleButton` |``| `20` |
| `Maintained` |``| `30` |

## Enumeration

```mermaid
classDiagram
    class E_Hmi_ButtonType {
        +None = 0
        +PushButton = 10
        +ToggleButton = 20
        +Maintained = 30
    }
```

## Values

| Name | Value |
| ---- | ----- |
| `None` | `0` |
| `PushButton` | `10` |
| `ToggleButton` | `20` |
| `Maintained` | `30` |

## Declaration

```st
(* Enumeration used for HMI buttons, type of button (Push, Toggle, Maintained) *)
{attribute &#39;qualified_only&#39;}
{attribute &#39;strict&#39;}
{attribute &#39;to_string&#39;}
TYPE E_Hmi_ButtonType :
(
	None 			:= 0,
	PushButton 		:= 10,
	ToggleButton	:= 20,
	Maintained		:= 30
);
END_TYPE
```

