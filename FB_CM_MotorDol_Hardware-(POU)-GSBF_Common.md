[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

# FB_CM_MotorDol_Hardware (FUNCTION_BLOCK)

Source: [GSBF_Common/POUs/4_Control_Modules/Motor/CM_MotorDol/CM_MotorDol/_Hardware/FB_CM_MotorDol_Hardware.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Motor/CM_MotorDol/CM_MotorDol/_Hardware/FB_CM_MotorDol_Hardware.TcPOU)

## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
| ---- | ---- | -------- | -------------- | ----------- |
| `p_itfFbForward` | Property | `ITF_DigitalInput` | | Get/Set hardware interface |
| `p_itfFbReverse` | Property | `ITF_DigitalInput` | | Get/Set hardware interface |
| `p_itfForward` | Property | `ITF_DigitalOutput` | | Get/Set hardware interface |
| `p_itfReverse` | Property | `ITF_DigitalOutput` | | Get/Set hardware interface |
| `p_itfStart` | Property | `ITF_DigitalOutput` | | Get/Set hardware interface |
| `p_itfThThermOk` | Property | `ITF_DigitalInput` | | Get/Set hardware interface |
| `m_Main` | Method | `` | FB_Base | Main method of the FB |
| `p_sInstancePath` | Property | `T_MaxString` | FB_Base |  |

## Declaration

```st
FUNCTION_BLOCK FB_CM_MotorDol_Hardware EXTENDS FB_Base IMPLEMENTS ITF_CM_MotorDol_Hardware
VAR
    s_fbThThermOk 						: FB_DigitalInput;
    s_fbFbForward 						: FB_DigitalInput;
    s_fbFbReverse 						: FB_DigitalInput;
                                                          
    s_fbStart 							: FB_DigitalOutput;
    s_fbForward 						: FB_DigitalOutput;
    s_fbReverse 						: FB_DigitalOutput;
END_VAR
```

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_fbThThermOk` | [FB_DigitalInput](FB_DigitalInput-%28POU%29-GSBF_Common) | `` |  |
| `s_fbFbForward` | [FB_DigitalInput](FB_DigitalInput-%28POU%29-GSBF_Common) | `` |  |
| `s_fbFbReverse` | [FB_DigitalInput](FB_DigitalInput-%28POU%29-GSBF_Common) | `` |  |
| `s_fbStart` | [FB_DigitalOutput](FB_DigitalOutput-%28POU%29-GSBF_Common) | `` |  |
| `s_fbForward` | [FB_DigitalOutput](FB_DigitalOutput-%28POU%29-GSBF_Common) | `` |  |
| `s_fbReverse` | [FB_DigitalOutput](FB_DigitalOutput-%28POU%29-GSBF_Common) | `` |  |

## Properties

| Name | Type |
| ---- | ---- |
| `p_itfFbForward` | `ITF_DigitalInput` |
| `p_itfFbReverse` | `ITF_DigitalInput` |
| `p_itfForward` | `ITF_DigitalOutput` |
| `p_itfReverse` | `ITF_DigitalOutput` |
| `p_itfStart` | `ITF_DigitalOutput` |
| `p_itfThThermOk` | `ITF_DigitalInput` |
