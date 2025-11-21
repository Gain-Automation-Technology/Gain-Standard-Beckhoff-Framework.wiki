[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

# FB_CM_Valve_Hardware (FUNCTION_BLOCK)

Source: [GSBF_Common/POUs/4_Control_Modules/Valve/CM_Valve/_Hardware/FB_CM_Valve_Hardware.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Valve/CM_Valve/_Hardware/FB_CM_Valve_Hardware.TcPOU)

## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
| ---- | ---- | -------- | -------------- | ----------- |
| `p_ItfFbOff` | Property | `ITF_DigitalInput` | | Get/Set hardware interface |
| `p_ItfFbOn` | Property | `ITF_DigitalInput` | | Get/Set hardware interface |
| `p_itfVvOff` | Property | `ITF_DigitalOutput` | | Get/Set hardware interface |
| `p_itfVvOn` | Property | `ITF_DigitalOutput` | | Get/Set hardware interface |
| `m_Main` | Method | `` | FB_Base | Main method of the FB |
| `p_sInstancePath` | Property | `T_MaxString` | FB_Base |  |

## Declaration

```st
FUNCTION_BLOCK FB_CM_Valve_Hardware EXTENDS FB_Base IMPLEMENTS ITF_CM_Valve_Hardware
VAR
	s_fbFbOn						: FB_DigitalInput;
	s_fbFbOff						: FB_DigitalInput;
	s_fbVvOn						: FB_DigitalOutput;
	s_fbVvOff						: FB_DigitalOutput;
END_VAR
```

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_fbFbOn` | [FB_DigitalInput](FB_DigitalInput-%28POU%29-GSBF_Common) | `` |  |
| `s_fbFbOff` | [FB_DigitalInput](FB_DigitalInput-%28POU%29-GSBF_Common) | `` |  |
| `s_fbVvOn` | [FB_DigitalOutput](FB_DigitalOutput-%28POU%29-GSBF_Common) | `` |  |
| `s_fbVvOff` | [FB_DigitalOutput](FB_DigitalOutput-%28POU%29-GSBF_Common) | `` |  |

## Properties

| Name | Type |
| ---- | ---- |
| `p_ItfFbOff` | `ITF_DigitalInput` |
| `p_ItfFbOn` | `ITF_DigitalInput` |
| `p_itfVvOff` | `ITF_DigitalOutput` |
| `p_itfVvOn` | `ITF_DigitalOutput` |
