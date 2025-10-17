[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/1_Management_Layer/MachineControlsManagement/_Config/FB_MachineControlsManager_Config.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/1_Management_Layer/MachineControlsManagement/_Config/FB_MachineControlsManager_Config.TcPOU)

# FB_MachineControlsManager_Config (FUNCTION_BLOCK)

## Declaration

```st
FUNCTION_BLOCK FB_MachineControlsManager_Config EXTENDS FB_BaseExt_Config IMPLEMENTS ITF_MachineControlsManager_Config
VAR
	// Digital inputs
	s_aItfDiBtnStart				: ARRAY[1..Param_Machine.c_nMachineControlsManager_NrOfStartButtons] OF ITF_DigitalInput_Config;
	s_aItfDiBtnStop 				: ARRAY[1..Param_Machine.c_nMachineControlsManager_NrOfStopButtons] OF ITF_DigitalInput_Config;
	
	// Digital outputs
	s_itfDoStartButtonLight			: ITF_DigitalOutput_Config;
	s_itfDoStopButtonLight			: ITF_DigitalOutput_Config;
	
	// Others
	s_tmStartButtonLight_FlashTime	: TIME := T#500MS;	// Duration of a flash of the start button light.
	s_itfStackLight					: ITF_StackLight_Config; // Configuration of the stacklight
END_VAR
```

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_aItfDiBtnStart` | `ARRAY[1..Param_Machine.c_nMachineControlsManager_NrOfStartButtons] OF ITF_DigitalInput_Config` | `` | Digital inputs |
| `s_aItfDiBtnStop` | `ARRAY[1..Param_Machine.c_nMachineControlsManager_NrOfStopButtons] OF ITF_DigitalInput_Config` | `` |  |
| `s_itfDoStartButtonLight` | `ITF_DigitalOutput_Config` | `` | Digital outputs |
| `s_itfDoStopButtonLight` | `ITF_DigitalOutput_Config` | `` |  |
| `s_tmStartButtonLight_FlashTime` | `TIME` | `T#500MS` | Duration of a flash of the start button light. |
| `s_itfStackLight` | `ITF_StackLight_Config` | `` | Configuration of the stacklight |

## Properties

| Name | Type |
| ---- | ---- |
| `p_aItfDiBtnStart` | `` |
| `p_aItfDiBtnStop` | `` |
| `p_itfDoStartButtonLight` | `` |
| `p_itfDoStopButtonLight` | `` |
| `p_itfStackLight` | `` |
| `p_tmStartButtonLight_FlashTime` | `` |
