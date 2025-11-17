
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [Data Types](all-Data-Types) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/4_Control_Modules/Motion/_DUTs/E_CM_Servo_ReferenceSwitchType.TcDUT](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Motion/_DUTs/E_CM_Servo_ReferenceSwitchType.TcDUT)

# E_CM_Servo_ReferenceSwitchType (ENUM)

## Structure

```mermaid
classDiagram
    class E_CM_Servo_ReferenceSwitchType {
        <<enumeration>>
        TORQUE,			//Move till torque is higher than 90% of the maximum reference torque setting. Change direction and move till torque lower than 70%.
        ENDSWITCH,		//Move till the endswitch or home sensor.
        EXTERNAL		//Custom reference switch connect to input i_bExtReferenceSignal
    }

    %% Styling
    classDef enumClass fill:#fff2cc,stroke:#d6b656,stroke-width:2px
    class E_CM_Servo_ReferenceSwitchType enumClass
```

## Members

| Name | Type | Init | 			Description			 |
| ---- | ---- | ---- | ----------- |
| `TORQUE,			//Move till torque is higher than 90% of the maximum reference torque setting. Change direction and move till torque lower than 70%.` |``| `` |  |
| `ENDSWITCH,		//Move till the endswitch or home sensor.` |``| `` |  |
| `EXTERNAL		//Custom reference switch connect to input i_bExtReferenceSignal` |``| `` |  |

## Declaration

```st
(* (* Enum for CM_Servo_Base, type of reference used to home axis *) *)
TYPE E_CM_Servo_ReferenceSwitchType :
(
	TORQUE,			//Move till torque is higher than 90% of the maximum reference torque setting. Change direction and move till torque lower than 70%.
	ENDSWITCH,		//Move till the endswitch or home sensor.
	EXTERNAL		//Custom reference switch connect to input i_bExtReferenceSignal
);
END_TYPE
```

