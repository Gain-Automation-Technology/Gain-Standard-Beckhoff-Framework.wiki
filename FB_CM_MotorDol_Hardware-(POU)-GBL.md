[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Motor/CM_MotorDol/CM_MotorDol/_Hardware/FB_CM_MotorDol_Hardware.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Motor/CM_MotorDol/CM_MotorDol/_Hardware/FB_CM_MotorDol_Hardware.TcPOU)

# FB_CM_MotorDol_Hardware (FUNCTION_BLOCK)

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
| `s_fbThThermOk` | `FB_DigitalInput` | `` |  |
| `s_fbFbForward` | `FB_DigitalInput` | `` |  |
| `s_fbFbReverse` | `FB_DigitalInput` | `` |  |
| `s_fbStart` | `FB_DigitalOutput` | `` |  |
| `s_fbForward` | `FB_DigitalOutput` | `` |  |
| `s_fbReverse` | `FB_DigitalOutput` | `` |  |

## Properties

| Name | Type |
| ---- | ---- |
| `p_itfFbForward` | `` |
| `p_itfFbReverse` | `` |
| `p_itfForward` | `` |
| `p_itfReverse` | `` |
| `p_itfStart` | `` |
| `p_itfThThermOk` | `` |
