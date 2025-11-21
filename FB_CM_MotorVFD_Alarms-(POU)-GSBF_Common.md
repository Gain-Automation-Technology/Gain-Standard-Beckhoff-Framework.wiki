[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

# FB_CM_MotorVFD_Alarms (FUNCTION_BLOCK)

Source: [GSBF_Common/POUs/4_Control_Modules/Motor/CM_MotorVFD/_Alarms/FB_CM_MotorVFD_Alarms.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Motor/CM_MotorVFD/_Alarms/FB_CM_MotorVFD_Alarms.TcPOU)

## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
| ---- | ---- | -------- | -------------- | ----------- |
| `p_itfAlmDriveOverload` | Property | `ITF_AlarmHandler` | | Get/Set alarm interface |
| `p_itfAlmThermal` | Property | `ITF_AlarmHandler` | | Get/Set alarm interface |
| `m_Main` | Method | `` | FB_Base | Main method of the FB |
| `p_sInstancePath` | Property | `T_MaxString` | FB_Base |  |

## Declaration

```st
FUNCTION_BLOCK FB_CM_MotorVFD_Alarms EXTENDS FB_Base IMPLEMENTS ITF_CM_MotorVFD_Alarms
VAR
	s_fbAlmThermal		 				: FB_AlarmHandler;
	s_fbAlmDriveOverload				: FB_AlarmHandler;
END_VAR
```

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_fbAlmThermal` | [FB_AlarmHandler](FB_AlarmHandler-%28POU%29-GSBF_Common) | `` |  |
| `s_fbAlmDriveOverload` | [FB_AlarmHandler](FB_AlarmHandler-%28POU%29-GSBF_Common) | `` |  |

## Properties

| Name | Type |
| ---- | ---- |
| `p_itfAlmDriveOverload` | `ITF_AlarmHandler` |
| `p_itfAlmThermal` | `ITF_AlarmHandler` |
