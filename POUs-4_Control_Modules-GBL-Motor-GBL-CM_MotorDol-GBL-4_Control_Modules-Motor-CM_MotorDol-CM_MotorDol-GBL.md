
<div style="margin-bottom: 12px;">
	<a href="../" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

# 4 Control Modules-GBL / Motor-GBL / CM MotorDol-GBL / CM Motor Dol-GBL (GBL)

## Implementation
📖 **Related POU:** [CM_MotorDol](CM_MotorDol-(POU)-GBL)
___
# Introduction
The motor Direct-OnLine are mainly used to control motors which are controlled by relay(s) without an actual position feedback.
___
# When to use this function
Use this function when an EM haves hardware like a relay which controls a motor without an actual position feedback.
___
# Hardware
This CM is connected to hardware by the following IO:
| Name | Type | Description | Optional |
|:------------|:-----------:|:----------|:----------:|
| Thermal Ok | Digital Input | Signal from the motor circuit breaker. When the circuit breaker is in the healthy state, then the signal is should be active | Yes |
| Feedback Forward | Digital Input | Signal to indicate the motor is running in the forward direction | Yes |
| Feedback Reverse | Digital Input | Signal to indicate the motor is running in the reverse direction | Yes |
| End Switch Forward | Digital Input | Signal to indicate the motor is not allowed to run further in the forward direction (Alarm is given when signal is active) | Yes |
| End Switch Reverse | Digital Input | Signal to indicate the motor is not allowed to run further in the reverse direction (Alarm is given when signal is active) | Yes |
| Start	| Digital Output | Signal to start the motor | Yes |
| Forward | Digital Output | Signal to start the motor in the forward direction | Yes |
| Reverse | Digital Output | Signal to start the motor in the reverse direction | Yes |

## Motor start signals
Most direct online motors are controlled by two hardware outputs, but can vary in two methods:
- A start signal and a (reverse) direction signal. 
Connect the digital outputs &#39;Start&#39; and &#39;Reverse&#39;.
Behavior:
  - When only the start signal is active the motor starts running in the forward direction.
  - When only the reverse or forward signal is active then the motor will _not_ run.
  - When the start and reverse signals are active then the motor starts running in the reverse direction
- A forward start signal and a reverse start signal.
Connect the digital outputs &#39;Forward&#39; and &#39;Reverse&#39;.
Behavior:
  - When only the forward signal is active, then the motor starts running in the forward direction.
  - When only the reverse signal is active, then the motor starts running in the reverse direction.
  - When both the forward and reverse signals are active, then the motor starts running in the forward direction.
___
# How to implement this function
## Declaration and Call
Declare this function in an EM (See [How to build an Equipment Module](How-to-build-an-Equipment-Module) for more info.)
This function should be called in the EM in the method _m_Modules.
For example
```Pascal
// Belt motor
s_cmBelt(
	i_bReqEnable			:= s_bStaEnable, 
	i_bReqReset			:= s_fbAlarmCollector.q_bReqReset, 
	i_bAlwManualCtrl		:= s_bAlwManualControl,
	i_itfAlarmCollector_Parent	:= s_fbAlarmCollector,  
	i_bReqSimulationOn		:= s_bStaSimulationOn,
	i_stConfig			:= s_stConfig.stCmBelt);
```
_i_stConfig_ is the link to the configuration data of this motor. This data is declared in the configuration struct of the EM. (See [How to build an Equipment Module](How-to-build-an-Equipment-Module) for more info.)
_All other inputs_ see [Base](4_Control_Modules-Base-GBL) for more information.


## Use of methods
These methods should only be called by an EM.
Base class methods (m_Main) are available at [Base](4_Control_Modules-Base-GBL).

### m_StartFwd
Use this method to start the motor in forward direction. This can be done, for example, in a sequencer.
```Pascal
//Start the belt motor in forward direction, when belt motor is started =&gt; go to the next step
E_MOD_LogicExample1_Seq_AutoExecute.Step1:
	IF s_cmBelt.m_StartFwd() THEN
		s_fbSeqControl.m_ReqStep(E_MOD_LogicExample1_Seq_AutoExecute.Step2);
	END_IF
```

### m_StartRev
Use this method to start the motor in reverse direction. This can be done, for example, in a sequencer.
```Pascal
//Start the belt motor in reverse direction, when belt motor is started =&gt; go to the next step
E_MOD_LogicExample1_Seq_AutoExecute.Step2:
	IF s_cmBelt.m_StartRev() THEN
		s_fbSeqControl.m_ReqStep(E_MOD_LogicExample1_Seq_AutoExecute.Step3);
	END_IF
```

### m_StatisticsReset
When this method is called, then all statistics of this CM are set to zero. For example by command from HMI.
```Pascal
// HMI commands to reset the statistics of the Belt motor
IF s_bCmdHmiBelt_StatisticsReset THEN
	IF s_cmBelt.m_StatisticsReset() THEN
		s_bCmdHmiBelt_StatisticsReset := FALSE;
	END_IF
END_IF
```

### m_Stop
Use this method to stop the motor. This can be done, for example, in a sequencer.
```Pascal
//Stop the belt motor, when belt motor is stopped =&gt; go to the next step
E_MOD_LogicExample1_Seq_AutoExecute.Step3:
	IF s_cmBelt.m_Stop() THEN
		s_fbSeqControl.m_ReqStep(E_MOD_LogicExample1_Seq_AutoExecute.Step4);
	END_IF
```### Function Blocks
- [CM_MotorDol](CM_MotorDol-(POU)-GBL)

### Subfolders
- [4 Control Modules-GBL / Motor-GBL / CM MotorDol-GBL / CM MotorDol-GBL / Alarms (GBL)](4_Control_Modules-Motor-CM_MotorDol-CM_MotorDol-_Alarms-GBL)

- [4 Control Modules-GBL / Motor-GBL / CM MotorDol-GBL / CM MotorDol-GBL / Config (GBL)](4_Control_Modules-Motor-CM_MotorDol-CM_MotorDol-_Config-GBL)

- [4 Control Modules-GBL / Motor-GBL / CM MotorDol-GBL / CM MotorDol-GBL / Hardware (GBL)](4_Control_Modules-Motor-CM_MotorDol-CM_MotorDol-_Hardware-GBL)

