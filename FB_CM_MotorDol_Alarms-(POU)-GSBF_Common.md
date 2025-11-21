[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

# FB_CM_MotorDol_Alarms (FUNCTION_BLOCK)

Source: [GSBF_Common/POUs/4_Control_Modules/Motor/CM_MotorDol/CM_MotorDol/_Alarms/FB_CM_MotorDol_Alarms.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Motor/CM_MotorDol/CM_MotorDol/_Alarms/FB_CM_MotorDol_Alarms.TcPOU)

## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
| ---- | ---- | -------- | -------------- | ----------- |
| `p_itfAlmFeedbackFwd` | Property | `ITF_AlarmHandler` | | Get/Set alarm interface |
| `p_itfAlmFeedbackRev` | Property | `ITF_AlarmHandler` | | Get/Set alarm interface |
| `p_itfAlmThermal` | Property | `ITF_AlarmHandler` | | Get/Set alarm interface |
| `m_Main` | Method | `` | FB_Base | Main method of the FB |
| `p_sInstancePath` | Property | `T_MaxString` | FB_Base |  |

## Declaration

```st
FUNCTION_BLOCK FB_CM_MotorDol_Alarms EXTENDS FB_Base IMPLEMENTS ITF_CM_MotorDol_Alarms
VAR
    s_fbAlmThermal		 				: FB_AlarmHandler;
    s_fbAlmFeedbackFwd					: FB_AlarmHandler;
    s_fbAlmFeedbackRev					: FB_AlarmHandler;
END_VAR
```

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_fbAlmThermal` | [FB_AlarmHandler](FB_AlarmHandler-%28POU%29-GSBF_Common) | `` |  |
| `s_fbAlmFeedbackFwd` | [FB_AlarmHandler](FB_AlarmHandler-%28POU%29-GSBF_Common) | `` |  |
| `s_fbAlmFeedbackRev` | [FB_AlarmHandler](FB_AlarmHandler-%28POU%29-GSBF_Common) | `` |  |

## Properties

| Name | Type |
| ---- | ---- |
| `p_itfAlmFeedbackFwd` | `ITF_AlarmHandler` |
| `p_itfAlmFeedbackRev` | `ITF_AlarmHandler` |
| `p_itfAlmThermal` | `ITF_AlarmHandler` |
