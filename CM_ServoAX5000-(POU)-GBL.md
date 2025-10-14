[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Motion/CM_ServoAX5000/CM_ServoAX5000.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Motion/CM_ServoAX5000/CM_ServoAX5000.TcPOU)

# CM_ServoAX5000 (FUNCTION_BLOCK)

## Description

CM_ServoAX5000 is used to control AX5000 series Servo Drives.
This control module extends the CM_Servo_Base and therefore inherits the properties and functionalities of CM_Servo_Base.

## Declaration

```st
(* CM_ServoAX5000 is used to control AX5000 series Servo Drives.
This control module extends the CM_Servo_Base and therefore inherits the properties and functionalities of CM_Servo_Base.
*)
FUNCTION_BLOCK CM_ServoAX5000 EXTENDS CM_Servo_Base
VAR_INPUT
END_VAR
VAR_OUTPUT
END_VAR
VAR
	I_DriveDiagCode				AT %I*	:	UDINT;												(* Diagnostic Code *)
	I_ActTorque					AT %I*	:	INT;												(* Actual Torque *)
	Q_MrTorque					AT %Q*	:	INT;												(* Requested Torque limit 1000 = 100% *)
END_VAR
```

## Methods

| Name | Returns |
| ---- | ------- |
| `_m_Alarms` | `` |
| `_m_BrakeControl` | `` |
| `m_Main` | `` |

## Properties

| Name | Type |
| ---- | ---- |
| `p_fStaActTorque` | `` |
