<div style="margin-bottom: 12px;">
  <a href="How-to" style="text-decoration:none;">⬅️ Back to How-to Guides</a>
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

```Pascal
METHOD PROTECTED _m_ServoLoop
VAR_INST
	s_fbVirtualServo		: CM_ServoAX8000; 
	s_hmiVirtualServoHmi		: HMI_CM_ServoAX8000;
 
	s_bReqEnable			: BOOL; 
	s_bReqDisable			: BOOL; 
	s_bReqMoveVel			: BOOL; 
	s_bReqReset			: BOOL; 
	s_bReqSimulationOn		: BOOL;
	
	s_fAcceleration			: REAL := 100.0; 
	s_fDeceleration			: REAL := 100.0; 
	s_fJerk				: REAL := 100.0; 
	s_fSpeed			: REAL := 100.0; 
	s_fOverride			: REAL := 100.0; 
	
	s_fbSeqControl			: FB_SeqControl; 
	s_eSeqStep			: E_Test_ServoVirtual_Seq;
END_VAR

s_fbVirtualServo(
	i_bEmrStopOk 	:= TRUE, 
	i_bReqEnable 	:= s_bReqEnable, 
	i_bReqReset 	:= s_bReqReset, 
	i_bDisableAxis 	:= s_bReqDisable,
	i_bReqSimulation:= s_bReqSimulationOn, 
	i_fOverride 	:= s_fOverride);

s_hmiVirtualServoHmi(i_itfModule:=s_fbVirtualServo, i_eCfgMoveAbs:=E_HMI_CM_SERVO_MoveAbsMode_Direction.MoveToAbsPosition);

//Exception handling
IF s_fbVirtualServo.p_eAlarmState >= E_Alarm_Severity.Error THEN 
	s_fbSeqControl.m_ReqStep(E_Test_ServoVirtual_Seq.Error); 
END_IF
	
//Sequencer
s_fbSeqControl(
	i_bReqStart 	:= s_bReqEnable, 
	i_rnActSeqStep 	:= s_eSeqStep,
	i_sActSeqStep 	:= TO_STRING(s_eSeqStep)); 
	
CASE s_eSeqStep OF 
	E_Test_ServoVirtual_Seq.Idle: 
		s_fbSeqControl.m_ReqStep(E_Test_ServoVirtual_Seq.Start); 
		
	E_Test_ServoVirtual_Seq.Start: 
		IF s_bReqEnable THEN 
			s_fbVirtualServo.m_PowerOn(); 
		END_IF
		
		IF s_fbVirtualServo.p_bStaEnable THEN 
			s_fbSeqControl.m_ReqStep(E_Test_ServoVirtual_Seq.ServoIdle); 
		END_IF
		
	E_Test_ServoVirtual_Seq.ServoIdle:
		IF s_bReqMoveVel THEN 
			s_fbSeqControl.m_ReqStep(E_Test_ServoVirtual_Seq.ServoMoveVelWait); 
		ELSIF NOT s_bReqEnable THEN 
			s_fbSeqControl.m_ReqStep(E_Test_ServoVirtual_Seq.ServoDisable); 
		END_IF; 
			
	E_Test_ServoVirtual_Seq.ServoMoveVelWait:
		IF s_fbVirtualServo.m_MoveVelocity(
			i_bCmdExecute := s_fbSeqControl.p_bStaEntry, 
			i_fAcceleration := s_fAcceleration, 
			i_fDeceleration := s_fDeceleration, 
			i_fJerk 		:= s_fJerk, 
			i_fSpeed 		:= s_fSpeed, 
			i_eDirection	:= MC_Direction.MC_Positive_Direction,
			i_ebuffermode	:= MC_BufferMode.MC_BlendingNext,
			i_sLogHint		:= 'Move Vel') 
		THEN 
			s_fbSeqControl.m_ReqStep(E_Test_ServoVirtual_Seq.ServoMoveVel); 
		END_IF

	E_Test_ServoVirtual_Seq.ServoMoveVel:
		IF NOT s_bReqMoveVel OR NOT s_bReqEnable THEN 
			s_bReqMoveVel := FALSE; 
			s_fbSeqControl.m_ReqStep(E_Test_ServoVirtual_Seq.ServoStoppingWait);
		END_IF; 
 
	E_Test_ServoVirtual_Seq.ServoStoppingWait:
		IF s_fbVirtualServo.m_Stop(
				i_bCmdExecute := s_fbSeqControl.p_bStaEntry, 
				i_fDeceleration := s_fDeceleration, 
				i_fJerk := s_fJerk)
		THEN 
			s_fbSeqControl.m_ReqStep(E_Test_ServoVirtual_Seq.ServoIdle);  
		END_IF
			
	E_Test_ServoVirtual_Seq.ServoDisable: 
		IF s_fbVirtualServo.m_PowerOff() THEN  
			s_bReqEnable := FALSE; 
			s_fbSeqControl.m_ReqStep(E_Test_ServoVirtual_Seq.Idle);  
		END_IF
	
	E_Test_ServoVirtual_Seq.Error: 
		IF NOT s_fbVirtualServo.p_eAlarmState >= E_Alarm_Severity.Error THEN 
			s_fbSeqControl.m_ReqStep(E_Test_ServoVirtual_Seq.Idle);
		END_IF
END_CASE
```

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