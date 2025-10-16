<div style="margin-bottom: 12px;">
  <a href="../How-to" style="text-decoration:none;">⬅️ Back to How-to Guides</a>
</div>
<div style="background: linear-gradient(135deg, #667eea 0%, #764ba2 100%); padding: 20px; border-radius: 8px; margin-bottom: 24px; color: white;">
  <h1 style="margin: 0; color: white; font-size: 28px;">📚 use CM Servo with examples</h1>
  <p style="margin: 8px 0 0 0; opacity: 0.9; font-size: 16px;">Gain Beckhoff Library - How-to Guide</p>
</div>

<div style="background: #f8f9fa; border-left: 4px solid #28a745; padding: 16px; margin-bottom: 24px;">
  <strong>💡 Quick Navigation</strong><br>
  Use your browser's table of contents (Ctrl+F to search) or the section headers below to quickly jump to specific parts of this guide.
</div>

<div style="max-width: 900px; font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif; line-height: 1.6;">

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
	

</div>

---

<div style="background: #f1f8ff; border: 1px solid #c5d6e8; border-radius: 6px; padding: 16px; margin-top: 32px;">
  <strong>📖 Need more help?</strong><br>
  <ul style="margin: 8px 0 0 0; padding-left: 20px;">
    <li>Check other <a href="../How-to.md">How-to guides</a></li>
    <li>Browse the <a href="../Home.md">library documentation</a></li>
    <li>Review the <a href="../Gain-PLC-Standard.md">PLC standards</a></li>
  </ul>
</div>