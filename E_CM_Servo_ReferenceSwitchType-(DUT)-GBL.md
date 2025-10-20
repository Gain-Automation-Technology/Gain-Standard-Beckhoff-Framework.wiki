
<div style="margin-bottom: 12px;">
	<a href="../" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

[Home](Home) · [Data Types](Data-Types) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Motion/_DUTs/E_CM_Servo_ReferenceSwitchType.TcDUT](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Motion/_DUTs/E_CM_Servo_ReferenceSwitchType.TcDUT)

# E_CM_Servo_ReferenceSwitchType (ENUM)

## Members

| Name | Type | Init |
| ---- | ---- | ---- |
| `TORQUE,			//Move till torque is higher than 90% of the maximum reference torque setting. Change direction and move till torque lower than 70%.` |``| `` |
| `ENDSWITCH,		//Move till the endswitch or home sensor.` |``| `` |
| `EXTERNAL		//Custom reference switch connect to input i_bExtReferenceSignal` |``| `` |

## Enumeration

```mermaid
classDiagram
    class E_CM_Servo_ReferenceSwitchType {
        +TORQUE = 
    }
```

## Values

| Name | Value |
| ---- | ----- |
| `TORQUE` | `` |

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

