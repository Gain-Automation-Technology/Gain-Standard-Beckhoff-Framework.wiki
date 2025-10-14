[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Motion/CM_ServoEL72xx/CM_ServoEL72XX.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Motion/CM_ServoEL72xx/CM_ServoEL72XX.TcPOU)

# CM_ServoEL72XX (FUNCTION_BLOCK)

## Description

CM_ServoEL72XX is used for EtherCAT Servomotor Terminals.
This control module extends the CM_Servo_Base and therefore inherits the properties and functionalities of CM_Servo_Base.

## Declaration

```st
(* CM_ServoEL72XX is used for EtherCAT Servomotor Terminals.
This control module extends the CM_Servo_Base and therefore inherits the properties and functionalities of CM_Servo_Base.
*)
FUNCTION_BLOCK CM_ServoEL72XX EXTENDS CM_Servo_Base
VAR_INPUT
END_VAR
VAR_OUTPUT
END_VAR
VAR
	I_DriveDiagCode				AT %I*	:	UINT;												(* Diagnostic Code *)
	Q_MrTorque					AT %Q*	:	INT;												(* Requested Torque limit 1000 = 100% *)
END_VAR
```

## Methods

| Name | Returns |
| ---- | ------- |
| `_m_Alarms` | `` |
| `_m_BrakeControl` | `` |
| `m_Main` | `` |
