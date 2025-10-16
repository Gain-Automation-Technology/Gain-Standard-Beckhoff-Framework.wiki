
<div style="margin-bottom: 12px;">
	<a href="../" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

# 4 Control Modules-GBL / Valve-GBL / CM Valve-GBL (GBL)

## Implementation
📖 **Related POU:** [CM_Valve](CM_Valve-(POU)-GBL)
___
# Introduction #
The valve is used to control valves/cylinders which are controlled by relay(s) with or without digital position feedbacks.
___
# When to use this function
Use this function when an EM haves hardware like a valve or cylinder.
___
# Hardware #
This CM is connected to hardware by the following IO:
| Name | Type | Description | Optional |
|:------------|:-----------:|:----------|:----------:|
| s_afbDtFeedbackOn | Array of Digital Inputs | Signal(s) from the valve that it is in _on_ state. | Yes |
| s_afbDtFeedbackOff | Array of Digital Inputs | Signal(s) from the valve that it is in _off_ state. | Yes |
| s_fbVvOn	| Digital Output | Signal to open the valve | No |
| s_fbVvOff | Digital Output | Signal to close the valve | Yes |

## s_afbDtFeedbackOn / -Off array size ##
When using these feedback signals, make sure the array size is at an adequate size. Use the library parameter _c_nCmValve_MaxNrOfFeedbacks_ at [Param_Machine (Param)](/PLC-Library-documentation/GBL-library/PARAMs/Param_Machine-\(Param\)) to set the correct array size. See [How to change the value of constants in a library (parameter list)](How-to-change-the-value-of-constants-in-a-library-\(parameter-list\)) for more information on library parameters.
___
# How to implement this function #
## Declaration and Call ##
Declare this function in an EM (See [How to build an Equipment Module](How-to-build-an-Equipment-Module) for more info.)
This function should be called in the EM in the method _m_Modules.
For example
```Pascal
// Valve 1
s_stConfig.stCmValve1.stHardware.nCfgFeedbackOn := 0;
s_stConfig.stCmValve1.stHardware.nCfgFeedbackOff := 0;
s_stConfig.stCmValve1.stAlmBothOn.tmDelay	:= T#50MS;
s_cmValve1(
	i_bReqEnable		:= s_bStaEnable, 
	i_bReqReset			:= s_fbAlarmCollector.q_bReqReset,
	i_bAlwManualCtrl	:= s_bAlwManualControl,
	i_bReqSimulationOn		:= s_bStaSimulationOn,
	i_itfAlarmCollector_Parent	:= s_fbAlarmCollector,  
	i_stConfig			:= s_stConfig.stCmValve1);
```
_i_stConfig_ is the link to the configuration data of this valve. This data is declared in the configuration struct of the EM. (See [How to build an Equipment Module](How-to-build-an-Equipment-Module) for more info.)
_All other inputs_ see [Base](4_Control_Modules-Base-GBL) for more information.


## Use of methods ##
These methods should only be called by an EM.
Base class methods (m_Main) are available at [Base](4_Control_Modules-Base-GBL).

### m_On ###
Use this method to turn on (open) the valve. This can be done, for example, in a sequencer.
```Pascal
//Turn on the WaterInlet, when WaterInlet is on =&gt; go to the next step
E_MOD_LogicExample1_Seq_AutoExecute.Step3:
	IF s_cmWaterInlet.m_On() THEN
		s_fbSeqControl.m_ReqStep(E_MOD_LogicExample1_Seq_AutoExecute.Step4);
	END_IF
```

### m_Off ###
Use this method to turn off (close) the valve. This can be done, for example, in a sequencer.
```Pascal
//Turn off the WaterInlet, when WaterInlet is off =&gt; go to the next step
E_MOD_LogicExample1_Seq_AutoExecute.Step3:
	IF s_cmWaterInlet.m_Off() THEN
		s_fbSeqControl.m_ReqStep(E_MOD_LogicExample1_Seq_AutoExecute.Step4);
	END_IF
```

### m_StatisticsReset ###
When this method is called, then all statistics of this CM are set to zero. For example by command from HMI.
```Pascal
// HMI commands to reset the statistics of the Belt motor
IF s_bCmdHmiWaterInlet_StatisticsReset THEN
	IF s_cmWaterInlet.m_StatisticsReset() THEN
		s_bCmdHmiWaterInlet_StatisticsReset := FALSE;
	END_IF
END_IF
```

### m_Release ###
Use this method to release the valve, so both the outputs on and off are turned inactive. This can be done, for example, in a sequencer.
```Pascal
//Release the WaterInlet, when WaterInlet is released =&gt; go to the next step
E_MOD_LogicExample1_Seq_AutoExecute.Step3:
	IF s_cmWaterInlet.m_Release() THEN
		s_fbSeqControl.m_ReqStep(E_MOD_LogicExample1_Seq_AutoExecute.Step4);
	END_IF
```### Function Blocks
- [CM_Valve](CM_Valve-(POU)-GBL)

### Subfolders
- [4 Control Modules-GBL / Valve-GBL / CM Valve-GBL / Alarms (GBL)](4_Control_Modules-Valve-CM_Valve-_Alarms-GBL)

- [4 Control Modules-GBL / Valve-GBL / CM Valve-GBL / Config (GBL)](4_Control_Modules-Valve-CM_Valve-_Config-GBL)

- [4 Control Modules-GBL / Valve-GBL / CM Valve-GBL / Hardware (GBL)](4_Control_Modules-Valve-CM_Valve-_Hardware-GBL)

- [4 Control Modules-GBL / Valve-GBL / CM Valve-GBL / Statistics (GBL)](4_Control_Modules-Valve-CM_Valve-_Statistics-GBL)

