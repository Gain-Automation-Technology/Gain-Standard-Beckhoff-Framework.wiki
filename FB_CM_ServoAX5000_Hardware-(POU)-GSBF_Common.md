[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

# FB_CM_ServoAX5000_Hardware (FUNCTION_BLOCK)

Source: [GSBF_Common/POUs/4_Control_Modules/Motion/CM_ServoAX5000/_Hardware/FB_CM_ServoAX5000_Hardware.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Motion/CM_ServoAX5000/_Hardware/FB_CM_ServoAX5000_Hardware.TcPOU)

## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
| ---- | ---- | -------- | -------------- | ----------- |
| `p_itfDtReference` | Property | `ITF_DigitalInput` | | Get/Set hardware interface |
| `p_nActTorque` | Property | `INT` | | Get the actual torque the hardware |
| `p_nDriveDiagCode` | Property | `UDINT` | | Get the drive diagnose from the hardware |
| `p_nSetTorque` | Property | `INT` | | Get the actual torque the hardware |
| `m_Main` | Method | `` | FB_Base | Main method of the FB |
| `p_sInstancePath` | Property | `T_MaxString` | FB_Base |  |

## Declaration

```st
FUNCTION_BLOCK FB_CM_ServoAX5000_Hardware EXTENDS FB_Base IMPLEMENTS ITF_CM_ServoAX5000_Hardware
VAR
    s_DtReference 						: FB_DigitalInput;
	I_DriveDiagCode				AT %I*	:	UDINT;												(* Diagnostic Code *)
	I_ActTorque					AT %I*	:	INT;												(* Actual Torque *)
	Q_MrTorque					AT %Q*	:	INT;												(* Requested Torque limit 1000 = 100% *)
END_VAR
```

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_DtReference` | [FB_DigitalInput](FB_DigitalInput-%28POU%29-GSBF_Common) | `` |  |

## Methods

| Name | Returns |
| ---- | ------- |
| `_m_Init` | `` |

## Properties

| Name | Type |
| ---- | ---- |
| `p_itfDtReference` | `ITF_DigitalInput` |
| `p_nActTorque` | `INT` |
| `p_nDriveDiagCode` | `UDINT` |
| `p_nSetTorque` | `INT` |
