
<div style="margin-bottom: 12px;">
	<a href="GBL-library" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

# 4 Control Modules-GBL / Motor-GBL / CM MotorDol-GBL / CM Motor Dol Analog Position Feedback-GBL (GBL)

## Implementation
📖 **Related POU:** [CM_MotorDol_AF](CM_MotorDol_AF-(POU)-GBL)
___
# Introduction #
The motor Direct-OnLine with analog position feedback are mainly used to control motors which are controlled by relay(s) and have an actual position feedback.
This CM uses the CM_MotorDol as base class.
___
# When to use this function
Use this function when an EM haves hardware like a relay which controls a motor and haves hardware for an actual position feedback.
___
# Hardware #
This CM is connected to hardware by the following IO:
| Name | Type | Description | Optional |
|:------------|:-----------:|:----------|:----------:|
| Base class | | See for more information the [CM_MotorDol](4_Control_Modules-CM_MotorDol-GBL) | No |
| Actual Position | Analog input | Signal to indicate the actual position of the motor. | No |
___
# How to implement this function #
## Declaration and Call ##
Declare this function in an EM (See [How to build an Equipment Module](How-to-build-an-Equipment-Module) for more info.)
This function should be called in the EM in the method _m_Modules.
For example
```Pascal
// Belt motor
s_cmBelt(
	i_bReqEnable			:= s_bStaEnable, 
	i_bReqReset			:= s_fbAlarmCollector.q_bReqReset, 
	i_bAlwManualCtrl		:= s_bAlwManualControl,
	i_bReqSimulationOn		:= s_bStaSimulationOn,
	i_itfAlarmCollector_Parent	:= s_fbAlarmCollector,  
	i_stConfig			:= s_stConfig.stCmBelt.stCmMotorDol,
	i_stConfig_AF			:= s_stConfig.stCmBelt);
```
_i_stConfig_ is the link to the configuration data of this motor (the CM_MotorDOL part). This data is a member of the configuration struct of the CM_MotorDol_AF.
_i_stConfig_AF_ is the link to the configuration data of this motor. This data is declared in the configuration struct of the EM. (See [How to build an Equipment Module](How-to-build-an-Equipment-Module) for more info.)
_All other inputs_ see [Base](4_Control_Modules-Base-GBL) for more information.

## Use of methods ##
These methods should only be called by an EM.
Base class methods are available at [CM_MotorDol](4_Control_Modules-CM_MotorDol-GBL)

### m_MoveToPosition ###
Use this method to let the motor run to a specific position. This can be done, for example, in a sequencer.
```Pascal
//Start the belt motor to run to a specific position, when belt motor is in position => go to the next step
E_MOD_LogicExample1_Seq_AutoExecute.Step2:
	IF s_cmBelt.m_MoveToPosition(i_fPosition := 200.0) THEN
		s_fbSeqControl.m_ReqStep(E_MOD_LogicExample1_Seq_AutoExecute.Step3);
	END_IF
```### Function Blocks
- [CM_MotorDol_AF](CM_MotorDol_AF-(POU)-GBL)

