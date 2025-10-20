
<div style="margin-bottom: 12px;">
	<a href="../" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

[Home](Home) · [Data Types](Data-Types) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Motion/_DUTs/E_CM_Encoder_AxisType.TcDUT](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Motion/_DUTs/E_CM_Encoder_AxisType.TcDUT)

# E_CM_Encoder_AxisType (ENUM)

## Members

| Name | Type | Init |
| ---- | ---- | ---- |
| `LINEAR` |``| `` |
| `ROTATION` |``| `` |

## Enumeration

```mermaid
classDiagram
    class E_CM_Encoder_AxisType {
        +LINEAR = 
        +ROTATION = 
    }
```

## Values

| Name | Value |
| ---- | ----- |
| `LINEAR` | `` |
| `ROTATION` | `` |

## Declaration

```st
(* Enum for CM_Servo_Base, type of the axis, Linear or Rotation *)
{attribute &#39;qualified_only&#39;}
TYPE E_CM_Encoder_AxisType :
(
	LINEAR,
	ROTATION
);
END_TYPE
```

