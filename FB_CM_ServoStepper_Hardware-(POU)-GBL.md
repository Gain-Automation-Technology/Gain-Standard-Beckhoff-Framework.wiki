[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Motion/CM_ServoStepper/_Hardware/FB_CM_ServoStepper_Hardware.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Motion/CM_ServoStepper/_Hardware/FB_CM_ServoStepper_Hardware.TcPOU)

# FB_CM_ServoStepper_Hardware (FUNCTION_BLOCK)

## Declaration

```st
FUNCTION_BLOCK FB_CM_ServoStepper_Hardware EXTENDS FB_Base IMPLEMENTS ITF_CM_ServoStepper_Hardware
VAR
    s_DtReference 						: FB_DigitalInput;
	I_DriveDiagCode				AT %I*	: UDINT;												(* Diagnostic Code *)
END_VAR
```

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_DtReference` | `FB_DigitalInput` | `` |  |

## Methods

| Name | Returns |
| ---- | ------- |
| `_m_Init` | `` |

## Properties

| Name | Type |
| ---- | ---- |
| `p_itfDtReference` | `` |
| `p_nDriveDiagCode` | `` |
