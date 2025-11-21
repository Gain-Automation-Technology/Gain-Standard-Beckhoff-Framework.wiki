[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

# FB_CM_ValveAnalog_Hardware (FUNCTION_BLOCK)

Source: [GSBF_Common/POUs/4_Control_Modules/Valve/CM_ValveAnalog/_Hardware/FB_CM_ValveAnalog_Hardware.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Valve/CM_ValveAnalog/_Hardware/FB_CM_ValveAnalog_Hardware.TcPOU)

## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
| ---- | ---- | -------- | -------------- | ----------- |
| `p_itfActPosition` | Property | `ITF_AnalogInput` | | Get/Set hardware interface |
| `p_itfReqPosition` | Property | `ITF_AnalogOutput` | | Get/Set hardware interface |
| `m_Main` | Method | `` | FB_Base | Main method of the FB |
| `p_sInstancePath` | Property | `T_MaxString` | FB_Base |  |

## Declaration

```st
FUNCTION_BLOCK FB_CM_ValveAnalog_Hardware EXTENDS FB_Base IMPLEMENTS ITF_CM_ValveAnalog_Hardware
VAR
	s_aoReqPosition					: FB_AnalogOutput;
	s_aiActPosition					: FB_AnalogInput;
END_VAR
```

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_aoReqPosition` | [FB_AnalogOutput](FB_AnalogOutput-%28POU%29-GSBF_Common) | `` |  |
| `s_aiActPosition` | [FB_AnalogInput](FB_AnalogInput-%28POU%29-GSBF_Common) | `` |  |

## Properties

| Name | Type |
| ---- | ---- |
| `p_itfActPosition` | `ITF_AnalogInput` |
| `p_itfReqPosition` | `ITF_AnalogOutput` |
