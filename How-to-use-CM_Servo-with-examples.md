## METHOD PROTECTED _m_AutoStarting ##


s_fbSeqControl(
	i_bcmdReset		:= i_bCmdReset,
	i_bStaError		:= i_bStaError,
	i_nSeqStep		:= s_eStartingSequence,
	i_sStepName		:= TO_STRING(s_eStartingSequence),
	q_eActState		=> _m_AutoStarting);
	
CASE s_eStartingSequence OF
	
	E_MOD_Drum_AutoStarting.Idle:
		;
		
	E_MOD_Drum_AutoStarting.Start:
		s_eStartingSequence := E_MOD_Drum_AutoStarting.EnableAxes;
		
	E_MOD_Drum_AutoStarting.EnableAxes:
		IF s_devServoDrum.m_Enable() THEN
			s_eStartingSequence := E_MOD_Drum_AutoStarting.ReferenceAxes;
		END_IF
		
	E_MOD_Drum_AutoStarting.ReferenceAxes:
		IF s_devServoDrum.m_ReferenceDrive(
								i_bCmdReset 		:= s_fbSeqControl.q_bStaEntry,
								i_bForceReference 	:= FALSE)
		THEN
			s_eStartingSequence := E_MOD_Drum_AutoStarting.SetModuleVmPos;
		END_IF		

	E_MOD_Drum_AutoStarting.SetModuleVmPos:
		IF p_nSingleCycleSize = 0 THEN
			_p_Log.m_SetForce();
			_p_Log.m_AddText('p_nSingleCycleSize = 0, cannot calculate VM position.');
			_p_Log.m_WriteToLog(i_eLogSeverity := E_LogSeverity.Error);
			
			s_eStartingSequence := E_MOD_Drum_AutoStarting.Error;
			RETURN;
		END_IF
	
		IF s_devServoModuleVm.m_SetActualPosition(
			i_bCmdReset := s_fbSeqControl.q_bStaEntry,
			i_fPosition := s_iMachineStatus.p_iMasterAxisRef.p_stAxisRef.NcToPlc.ModuloActPos / p_nSingleCycleSize)
		THEN
			s_eStartingSequence := E_MOD_Drum_AutoStarting.CoupleDrumToLocalVm;
		END_IF
		
	E_MOD_Drum_AutoStarting.CoupleDrumToLocalVm:
		IF s_devServoDrum.m_GearInStatic(
				i_bCmdReset		:= s_fbSeqControl.q_bStaEntry,
				i_fAcceleration	:= s_devServoDrum.q_stParameterSet.fAcceleration,
				i_fDeceleration	:= s_devServoDrum.q_stParameterSet.fDeceleration,
				i_fJerk			:= s_devServoDrum.q_stParameterSet.fJerk,
				i_fMasterScale	:= p_fRowSize,
				i_fSlaveScale	:= s_iMachineStatus.p_iMasterAxisRef.p_stAxisParameters.fEncModuloFactor,
				i_iMaster		:= s_devServoModuleVm)
		THEN
			s_eStartingSequence := E_MOD_Drum_AutoStarting.CoupleLocalVmToMaster;
		END_IF
		
	E_MOD_Drum_AutoStarting.CoupleLocalVmToMaster:
		IF s_devServoModuleVm.m_GearInStatic(
				i_bCmdReset		:= s_fbSeqControl.q_bStaEntry,
				i_fAcceleration	:= s_devServoModuleVm.q_stParameterSet.fAcceleration,
				i_fDeceleration	:= s_devServoModuleVm.q_stParameterSet.fDeceleration,
				i_fJerk			:= s_devServoModuleVm.q_stParameterSet.fJerk,
				i_fMasterScale	:= p_nSingleCycleSize,
				i_fSlaveScale	:= 1,
				i_iMaster		:= s_iMachineStatus.p_iMasterAxisRef)
		THEN
			s_eStartingSequence := E_MOD_Drum_AutoStarting.Ready;
		END_IF
	
	E_MOD_Drum_AutoStarting.Ready:
		;
END_CASE

## _m_ManualStarting ##
s_fbSeqControl(
	i_bcmdReset		:= i_bCmdReset,
	i_bStaError		:= i_bStaError,
	i_nSeqStep		:= s_eManualStartingSeq,
	i_sStepName		:= TO_STRING(s_eManualStartingSeq),
	q_eActState		=> _m_ManualStarting);
	
CASE s_eManualStartingSeq OF
	E_ModuleSeqBase.Idle:
		;
		
	E_ModuleSeqBase.Start:
		IF s_devServoDrum.m_Enable() THEN
			s_eManualStartingSeq := E_ModuleSeqBase.Ready;
		END_IF
	
	E_ModuleSeqBase.Ready:
		;
		
	E_ModuleSeqBase.Error:
		;
END_CASE
	