[Home](Home) · [POUs](POUs) · [GBL_HMI](GBL_HMI-library)

Source: [GBL_HMI/POUs/1_Management_Layer/AlarmManagement/AlarmHandler/FB_AlarmHandler_HmiGain.TcPOU](https://github.com/Gain-Automation-Technology/GBL_HMI/blob/main/GBL_HMI/POUs/1_Management_Layer/AlarmManagement/AlarmHandler/FB_AlarmHandler_HmiGain.TcPOU)

# FB_AlarmHandler_HmiGain (FUNCTION_BLOCK)

## Declaration

```st
{attribute 'reflection'} 
FUNCTION_BLOCK FB_AlarmHandler_HmiGain EXTENDS FB_Base
VAR_INPUT
	i_itfAlarmHandler	: ITF_AlarmHandler;
	i_nCfgLocation		: INT := 0; // Location / area of alarm; delault 0
END_VAR
VAR
	s_bAlmActiveOld	: BOOL;
	
	//Configuration
	s_bConfigOk		: BOOL;
	s_nWordNo 		: INT;
	s_nBitNo 		: INT;
	
END_VAR
```

## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_itfAlarmHandler` | `ITF_AlarmHandler` | `` |  |
| `i_nCfgLocation` | `INT` | `0` | Location / area of alarm; delault 0 |

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_bAlmActiveOld` | `BOOL` | `` |  |
| `s_bConfigOk` | `BOOL` | `` | Configuration |
| `s_nWordNo` | `INT` | `` |  |
| `s_nBitNo` | `INT` | `` |  |

## Methods

| Name | Returns |
| ---- | ------- |
| `_m_Init` | `` |
| `_m_SetAlarmConfig` | `` |
| `m_Main` | `` |
| `m_ResetState` | `` |
| `m_SetState` | `` |
