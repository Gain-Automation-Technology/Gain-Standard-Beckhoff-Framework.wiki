
<div style="margin-bottom: 12px;">
	<a href="../" style="text-decoration:none;">⬅️ Back to GBL_XTS Library</a>
</div>

# 4 Control Modules-GBL XTS / CM Motion Group Base-GBL XTS (GBL_XTS)

## Implementation
📖 **Related POU:** [CM_MotionGroup_Base](CM_MotionGroup_Base-(POU)-GBL_XTS)
___
# Introduction
The CM_MotionGroup_Base is the base group for an axes group.

___
# How to implement this function
## Declaration and Call
Declare this function in an EM. (See [How to build an Equipment Module](How-to-build-an-Equipment-Module) for more info.)
This function should be called in the EM in the method _m_Modules.

Declaration example for a servo drive with collision avoidance functionality:
```Pascal
// Control modules
	s_cmMotionGroup		: CM_MotionGroup_Base;
```

## Use of methods
These methods should only be called by an EM.
Base class methods (m_Main) are available at Base.
The usage of all methods are explained by scenarios.

# Senarios
## Starting
Code example after the servo&#39;s are enabled and referenced
```Pascal
	E_EM_LogicExample1_Seq_AutoStarting.AddToCollisionGroup:	
		//Add all axis to group
		IF s_cmAxis1.m_AddAxisToGroup(
												i_bCmdExecute := s_fbSeqControl.q_bStaEntry, 
												i_tIdentInGroup := 1, 
												i_rAxesGroupRef  := s_cmMotionGroup.p_rstAxesGroupRef) 
			and s_cmAxis2.m_AddAxisToGroup(
												i_bCmdExecute := s_fbSeqControl.q_bStaEntry, 
												i_tIdentInGroup := 2, 
												i_rAxesGroupRef  := s_cmMotionGroup.p_rstAxesGroupRef) 

		THEN
			s_fbSeqControl.m_ReqStep(E_EM_LogicExample1_Seq_AutoStarting.EnableGroup);
		END_IF
		
	E_EM_LogicExample1_Seq_AutoStarting.EnableGroup:
		// Enable group
		IF s_cmMotionGroup.m_GroupEnable(i_bCmdExecute := s_fbSeqControl.q_bStaEntry) THEN
			s_fbSeqControl.m_ReqStep(E_EM_LogicExample1_Seq_AutoStarting.Ready);
		END_IF
```

##Stopping
Code snippet from the state &#39;Stopping&#39; or &#39;Aborting&#39;:
```Pascal
CASE s_eSeqCtrl_StopServos OF
	
	E_EM_LogicExample1_Seq_StopServos.Idle:
		;
		
	E_EM_LogicExample1_Seq_StopServos.Start:
		IF s_cmMotionGroup.p_bStaGroupErrorStop THEN
			s_fbSeqControl.m_ReqStep(E_EM_LogicExample1_Seq_StopServos.DisableGroup);
		ELSE
			s_fbSeqControl.m_ReqStep(E_EM_LogicExample1_Seq_StopServos.StopMoverGroup);
		END_IF
		

	E_EM_Transport_Seq_StopServos.StopMoverGroup:
		IF s_cmMotionGroup.m_GroupStop(
				i_bCmdExecute 		:= s_fbSeqControl.q_bStaEntry,
				i_fDeceleration		:= s_cmAxis1.fDecelerationMax,
				i_fJerk				:= s_cmAxis1.fJerk) 
		THEN
			s_fbSeqControl.m_ReqStep(E_EM_LogicExample1_Seq_StopServos.DisableGroup);
		END_IF

		//Add a time-out to be sure axis is disabled on time
		IF s_fbSeqControl.q_tmStepTime &gt; T#100MS THEN
			s_fbSeqControl.m_ReqStep(E_EM_LogicExample1_Seq_StopServos.DisableGroup);
		END_IF
		

		
	E_EM_LogicExample1_Seq_StopServos.DisableGroup:
		IF s_cmMotionGroup.m_GroupDisable(i_bCmdExecute := s_fbSeqControl.q_bStaEntry) 
		THEN
			s_fbSeqControl.m_ReqStep(E_EM_LogicExample1_Seq_StopServos.RemoveMoverGroup);
		END_IF	
	
		//Add a time-out to be sure axis is disabled on time
		IF s_fbSeqControl.q_tmStepTime &gt; T#100MS THEN
			s_fbSeqControl.m_ReqStep(E_EM_LogicExample1_Seq_StopServos.RemoveMoverGroup);
		END_IF


	E_EM_LogicExample1_Seq_StopServos.RemoveMoverGroup:
		IF s_cmMotionGroup.m_UngroupAllAxes(i_bCmdExecute := s_fbSeqControl.q_bStaEntry) 
		THEN
			s_fbSeqControl.m_ReqStep(E_EM_LogicExample1_Seq_StopServos.CheckAxes);
		END_IF
		
		//Add a time-out to be sure axis is disabled on time
		IF s_fbSeqControl.q_tmStepTime &gt; T#100MS THEN
			s_fbSeqControl.m_ReqStep(E_EM_LogicExample1_Seq_StopServos.CheckAxes);
		END_IF
		
	E_EM_LogicExample1_Seq_StopServos.CheckAxes:
		s_bStaAllDone := TRUE;	
		
		// Make sure all servos are stopped
			IF NOT s_cmAxis1.m_Stop(i_bCmdExecute := s_fbSeqControl.q_bStaEntry,
											i_fDeceleration := s_cmAxis1.p_rstAxisParameterSet.fDecelerationMax,
											i_fJerk := s_cmAxis1.p_rstAxisParameterSet.fJerk)
				AND  NOT s_cmAxis2.m_Stop(i_bCmdExecute := s_fbSeqControl.q_bStaEntry,
											i_fDeceleration := s_cmAxis2.p_rstAxisParameterSet.fDecelerationMax,
											i_fJerk := s_cmAxis2.p_rstAxisParameterSet.fJerk) 
			THEN
				s_bStaAllDone := FALSE;
			END_IF;
		END_FOR
		
		IF s_bStaAllDone THEN
			s_fbSeqControl.m_ReqStep(E_EM_LogicExample1_Seq_StopServos.DisableServos);
		END_IF	

		//Add a time-out to be sure axis is disabled on time
		IF s_fbSeqControl.q_tmStepTime &gt; T#100MS THEN
			s_fbSeqControl.m_ReqStep(E_EM_LogicExample1_Seq_StopServos.DisableServos);
		END_IF

	E_EM_LogicExample1_Seq_StopServos.DisableServos:
		s_bStaAllDone := TRUE;
	
		// Disable all servos 
		IF s_cmAxis1.m_PowerOff() AND s_cmAxis2.m_PowerOff() THEN
			s_fbSeqControl.m_ReqStep(E_EM_LogicExample1_Seq_StopServos.Ready);
		END_IF	

		//Add a time-out to be sure software is not hanging when disable axis failed
		IF s_fbSeqControl.q_tmStepTime &gt; T#100MS THEN
			s_fbSeqControl.m_ReqStep(E_EM_LogicExample1_Seq_StopServos.Ready);
		END_IF
		
	
	E_EM_LogicExample1_Seq_StopServos.Ready:
		;


```### Function Blocks
- [CM_MotionGroup_Base](CM_MotionGroup_Base-(POU)-GBL_XTS)

