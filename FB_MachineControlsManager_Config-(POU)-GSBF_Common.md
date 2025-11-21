[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

# FB_MachineControlsManager_Config (FUNCTION_BLOCK)

Source: [GSBF_Common/POUs/1_Management_Layer/MachineControlsManagement/_Config/FB_MachineControlsManager_Config.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/1_Management_Layer/MachineControlsManagement/_Config/FB_MachineControlsManager_Config.TcPOU)

## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
| ---- | ---- | -------- | -------------- | ----------- |
| `p_aItfDiBtnStart` | Property | `ARRAY[1..Param_Machine.c_nMachineControlsManager_NrOfStartButtons] OF ITF_DigitalInput_Config` | | Get/Set configuration |
| `p_aItfDiBtnStop` | Property | `ARRAY[1..Param_Machine.c_nMachineControlsManager_NrOfStopButtons] OF ITF_DigitalInput_Config` | | Get/Set configuration |
| `p_itfDoStartButtonLight` | Property | `ITF_DigitalOutput_Config` | | Get/Set configuration |
| `p_itfDoStopButtonLight` | Property | `ITF_DigitalOutput_Config` | | Get/Set configuration |
| `p_itfStackLight` | Property | `ITF_StackLight_Config` | | Get/Set configuration |
| `p_tmStartButtonLight_FlashTime` | Property | `TIME` | | Get/Set configuration |
| `m_Main` | Method | `` | FB_Base | Main method of the FB |
| `p_sInstancePath` | Property | `T_MaxString` | FB_Base |  |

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
| `s_aItfDiBtnStart` | [ARRAY[1..Param_Machine.c_nMachineControlsManager_NrOfStartButtons] OF ITF_DigitalInput_Config](ITF_DigitalInput_Config-%28ITF%29-GSBF_Common) | `` | Digital inputs |
| `s_aItfDiBtnStop` | [ARRAY[1..Param_Machine.c_nMachineControlsManager_NrOfStopButtons] OF ITF_DigitalInput_Config](ITF_DigitalInput_Config-%28ITF%29-GSBF_Common) | `` |  |
| `s_itfDoStartButtonLight` | [ITF_DigitalOutput_Config](ITF_DigitalOutput_Config-%28ITF%29-GSBF_Common) | `` | Digital outputs |
| `s_itfDoStopButtonLight` | [ITF_DigitalOutput_Config](ITF_DigitalOutput_Config-%28ITF%29-GSBF_Common) | `` |  |
| `s_tmStartButtonLight_FlashTime` | `TIME` | `T#500MS` | Duration of a flash of the start button light. |
| `s_itfStackLight` | [ITF_StackLight_Config](ITF_StackLight_Config-%28ITF%29-GSBF_Common) | `` | Configuration of the stacklight |

## Properties

| Name | Type |
| ---- | ---- |
| `p_aItfDiBtnStart` | `ARRAY[1..Param_Machine.c_nMachineControlsManager_NrOfStartButtons] OF ITF_DigitalInput_Config` |
| `p_aItfDiBtnStop` | `ARRAY[1..Param_Machine.c_nMachineControlsManager_NrOfStopButtons] OF ITF_DigitalInput_Config` |
| `p_itfDoStartButtonLight` | `ITF_DigitalOutput_Config` |
| `p_itfDoStopButtonLight` | `ITF_DigitalOutput_Config` |
| `p_itfStackLight` | `ITF_StackLight_Config` |
| `p_tmStartButtonLight_FlashTime` | `TIME` |
