
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [Data Types](all-Data-Types) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/4_Control_Modules/Motion/_DUTs/E_CM_Encoder_AxisType.TcDUT](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Motion/_DUTs/E_CM_Encoder_AxisType.TcDUT)

# E_CM_Encoder_AxisType (ENUM)

## Structure

```mermaid
classDiagram
    class E_CM_Encoder_AxisType {
        <<enumeration>>
        LINEAR
        ROTATION
    }

    %% Styling
    classDef enumClass fill:#fff2cc,stroke:#d6b656,stroke-width:2px
    class E_CM_Encoder_AxisType enumClass
```

## Members

| Name | Type | Init | 			Description			 |
| ---- | ---- | ---- | ----------- |
| `LINEAR` |``| `` |  |
| `ROTATION` |``| `` |  |

## Declaration

```st
(* Enum for CM_Servo_Base, type of the axis, Linear or Rotation *)
{attribute 'qualified_only'}
TYPE E_CM_Encoder_AxisType :
(
	LINEAR,
	ROTATION
);
END_TYPE
```

