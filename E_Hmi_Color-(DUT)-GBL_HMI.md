
<div style="margin-bottom: 12px;">
	<a href="GBL_HMI-library" style="text-decoration:none;">⬅️ Back to GBL_HMI Library</a>
</div>

[Home](Home) · [Data Types](Data-Types) · [GBL_HMI](GBL_HMI-library)

Source: [GBL_HMI/POUs/5_Auxiliary/HMI/Hmi_Button/DUTs/E_Hmi_Color.TcDUT](https://github.com/Gain-Automation-Technology/GBL_HMI/blob/main/GBL_HMI/POUs/5_Auxiliary/HMI/Hmi_Button/DUTs/E_Hmi_Color.TcDUT)

# E_Hmi_Color (ENUM)

## Structure

```mermaid
classDiagram
    class E_Hmi_Color {
        &lt;&lt;enumeration&gt;&gt;
        Gray,			(* 0 *
    }

    %% Styling
    classDef enumClass fill:#fff2cc,stroke:#d6b656,stroke-width:2px
    class E_Hmi_Color enumClass
```

## Members

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `Gray,			(* 0 *` |``| `` |  |

## Declaration

```st
(* Enumeration used for HMI LEDs, color of the LED *)
{attribute &#39;qualified_only&#39;}
{attribute &#39;strict&#39;}
{attribute &#39;to_string&#39;} 
TYPE E_Hmi_Color :
(
	Gray,			(* 0 *)
	Red,			(* 1 *)
	Green,			(* 2 *)
	Blue,			(* 3 *)
	Orange,			(* 4 *)
	Yellow,			(* 5 *)
	Black,			(* 6 *)
	White,			(* 7 *)
	LightGrey,		(* 8 *)
	LightRed,		(* 9 *)
	LightGreen,		(* 10 *)
	LightBlue,		(* 11 *)
	LightOrange,	(* 12 *)
	LightYellow,	(* 13 *)
	DarkGrey		(* 14 *)
);
END_TYPE
```

