[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

# FB_CM_MotorVFD_Hardware (FUNCTION_BLOCK)

Source: [GSBF_Common/POUs/4_Control_Modules/Motor/CM_MotorVFD/_Hardware/FB_CM_MotorVFD_Hardware.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Motor/CM_MotorVFD/_Hardware/FB_CM_MotorVFD_Hardware.TcPOU)

## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
| ---- | ---- | -------- | -------------- | ----------- |
| `p_itfActCurrent` | Property | `ITF_AnalogInput` | |  |
| `p_itfActSpeed` | Property | `ITF_AnalogInput` | |  |
| `p_itfDirection` | Property | `ITF_DigitalOutput` | | Get/Set hardware interface |
| `p_itfDriveOverload` | Property | `ITF_DigitalInput` | |  |
| `p_itfReady` | Property | `ITF_DigitalInput` | |  |
| `p_itfReset` | Property | `ITF_DigitalOutput` | |  |
| `p_itfRun` | Property | `ITF_DigitalOutput` | | Get/Set hardware interface |
| `p_itfSetSpeed` | Property | `ITF_AnalogOutput` | |  |
| `p_itfThThermOk` | Property | `ITF_DigitalInput` | | Get/Set hardware interface |
| `m_Main` | Method | `` | FB_Base | Main method of the FB |
| `p_sInstancePath` | Property | `T_MaxString` | FB_Base |  |

## Declaration

```st
FUNCTION_BLOCK FB_CM_MotorVFD_Hardware EXTENDS FB_Base IMPLEMENTS ITF_CM_MotorVFD_Hardware
VAR
    s_fbThThermOk 						: FB_DigitalInput;
	s_fbDriveOverload					: FB_DigitalInput;
	s_fbReady							: FB_DigitalInput;
	
	s_fbActSpeed						: FB_AnalogInput;
	s_fbActCurrent						: FB_AnalogInput;

	s_fbReset							: FB_DigitalOutput;
	s_fbRun								: FB_DigitalOutput;
	s_fbDirection						: FB_DigitalOutput;
    
	s_fbSetSpeed						: FB_AnalogOutput;
END_VAR
```

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_fbThThermOk` | [FB_DigitalInput](FB_DigitalInput-%28POU%29-GSBF_Common) | `` |  |
| `s_fbDriveOverload` | [FB_DigitalInput](FB_DigitalInput-%28POU%29-GSBF_Common) | `` |  |
| `s_fbReady` | [FB_DigitalInput](FB_DigitalInput-%28POU%29-GSBF_Common) | `` |  |
| `s_fbActSpeed` | [FB_AnalogInput](FB_AnalogInput-%28POU%29-GSBF_Common) | `` |  |
| `s_fbActCurrent` | [FB_AnalogInput](FB_AnalogInput-%28POU%29-GSBF_Common) | `` |  |
| `s_fbReset` | [FB_DigitalOutput](FB_DigitalOutput-%28POU%29-GSBF_Common) | `` |  |
| `s_fbRun` | [FB_DigitalOutput](FB_DigitalOutput-%28POU%29-GSBF_Common) | `` |  |
| `s_fbDirection` | [FB_DigitalOutput](FB_DigitalOutput-%28POU%29-GSBF_Common) | `` |  |
| `s_fbSetSpeed` | [FB_AnalogOutput](FB_AnalogOutput-%28POU%29-GSBF_Common) | `` |  |

## Properties

| Name | Type |
| ---- | ---- |
| `p_itfActCurrent` | `ITF_AnalogInput` |
| `p_itfActSpeed` | `ITF_AnalogInput` |
| `p_itfDirection` | `ITF_DigitalOutput` |
| `p_itfDriveOverload` | `ITF_DigitalInput` |
| `p_itfReady` | `ITF_DigitalInput` |
| `p_itfReset` | `ITF_DigitalOutput` |
| `p_itfRun` | `ITF_DigitalOutput` |
| `p_itfSetSpeed` | `ITF_AnalogOutput` |
| `p_itfThThermOk` | `ITF_DigitalInput` |
