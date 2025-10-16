<div style="margin-bottom: 12px;">
  <a href="../How-to" style="text-decoration:none;">⬅️ Back to How-to Guides</a>
</div>
<div style="background: linear-gradient(135deg, #667eea 0%, #764ba2 100%); padding: 20px; border-radius: 8px; margin-bottom: 24px; color: white;">
  <h1 style="margin: 0; color: white; font-size: 28px;">📚 build a standard sequencer</h1>
  <p style="margin: 8px 0 0 0; opacity: 0.9; font-size: 16px;">Gain Beckhoff Library - How-to Guide</p>
</div>

<div style="background: #f8f9fa; border-left: 4px solid #28a745; padding: 16px; margin-bottom: 24px;">
  <strong>💡 Quick Navigation</strong><br>
  Use your browser's table of contents (Ctrl+F to search) or the section headers below to quickly jump to specific parts of this guide.
</div>

<div style="max-width: 900px; font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif; line-height: 1.6;">

___

___
# Introduction
To create a standardized sequence, the following blocks are needed:
- [FB_SeqControl](/PLC-Library-documentation/GBL-library/POUs/5_Auxiliary/Sequence/FB_SeqControl-\(FB\))
- [F_SeqControl_Status](/PLC-Library-documentation/GBL-library/POUs/5_Auxiliary/Sequence/F_SeqControl_Status-\(FUN\)) (Optional)

## Best practices
- Put the call of the FB_SeqControl above the sequence-case.
- Put sequence exceptions above the call of the FB_SeqControl.
- Put the call of the F_SeqControl_PackMLcommands below the sequence-case.
___
# Declarations needed
- Declare s_fbSeqControl as FB_SeqControl.
- Declare s_eSeq as E_SeqBase (or any other enumeration which must have at least the enumeration entries as in E_SeqBase).
___
# Calls explained
Call s_fbSeqControl. 
- Input i_bReqStart should be a pulse of one cycle. This forces the the sequence to go from Idle (or any other) state to the Start state. 
- Input _i_rnActSeqStep_ is a reference to _s_eSeq_.
- Input _i_sActSeqStep_ is _s_eSeq_ converted to a string.
- Output _q_bStaEntry_ is one cycle active when the step is entered/activated.
- Output _q_bStaExit_ is one cycle active when the step is exit/ended.

Call F_SeqControl_PackMLcommands.
- Input _i_rnActSeqStep_ is a reference to  _s_eSeq_.
- Output _q_bStaFinished_ is active when the actual step number is equal or greater then Ready (including Error). For PackML methods, this output can be used to set the _StateComplete_ state.
- Output _q_bStaIdle_ is active when the actual step is Idle
- Output _q_bstaError_ is active when the actual step number is equal or greater then Error
___
# Example pseudo code
Note that the sample code is in order as described in 'Best practices'.
## Declarations
```Pascal
VAR_INST
	s_fbSeqControl	: FB_SeqControl;
	s_eSeq		: E_SeqBase;
END_VAR
```structured-text

## Example of sequence exceptions
```Pascal
// Sequence exceptions
// When fault001 active then go to error state
IF s_eSeq <> E_SeqBase.Idle
	AND s_eSeq < E_SeqBase.Ready
	AND s_bStaFault001
THEN
	s_fbSeqControl.m_ReqStep(E_SeqBase.Error);
END_IF

// When Step2 is active and not in position then go to step1
IF s_eSeq = E_SeqBase.Step2
	AND s_bStaNotInPosition
THEN
	s_fbSeqControl.m_ReqStep(E_SeqBase.Step1);
END_IF
```structured-text

## Example of a call of the Sequence control (in a none PackML method)
```Pascal
// Sequencer
s_fbSeqControl(
	i_bReqStart	:= i_bReqRestartSequence,
	i_rnActSeqStep	:= s_eSeq,
	i_sActSeqStep	:= TO_STRING(s_eSeq));
```structured-text

## Example of a call of the Sequence control (in a PackML method)
```Pascal
// Sequencer
s_fbSeqControl(
	i_bReqStart	:= s_fbPackML.p_bStateEntry,
	i_rnActSeqStep	:= s_eSeq,
	i_sActSeqStep	:= TO_STRING(s_eSeq));
```structured-text

## Example of a sequence
```Pascal
CASE s_eSeq OF
	E_SeqBase.Idle:
		; // Go to 'Start' by setting the i_bReqStart for one PLC cycle
	
	E_SeqBase.Start:
		IF s_bStaConditions THEN
			s_fbSeqControl.m_ReqStep(E_SeqBase.Ready);
		ELSIF NOT s_bStaConditions
			AND s_fbSeqControl.q_tmStepTime >= T#1M
		THEN
			s_fbSeqControl.m_ReqStep(E_SeqBase.Error);
		END_IF

	E_SeqBase.Ready:
		;

	E_SeqBase.Error:
		;

END_CASE
```structured-text

## Example of sequence state to local state
```Pascal
F_SeqControl_Status(
	i_rnActSeqStep := s_eSeq,
	q_bStaFinished	=> _m_DriveReset,
	q_bStaIdle	=> ,
	q_bStaError	=> );
```structured-text
## Example of sequence state to PackML state complete
```Pascal
s_fbPackML.p_bStateComplete	:= F_bSeqControl_StaFinished(s_eSeq);
```structured-text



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