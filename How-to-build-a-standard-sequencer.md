<div style="margin-bottom: 12px;">
  <a href="How-to" style="text-decoration:none;">⬅️ Back to How-to Guides</a>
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
- Put sequence exceptions above the call of the FB_SeqControl.
- Put the call of the FB_SeqControl above the sequence-case.
- Put a method call to update the sequencer at the end of the case.

## Example
```Pascal
//Do exceptions
IF Exeption THEN
	s_fbSeqControl.m_ReqStep(E_SeqBase.Error);
END_IF

//Call the sequence controller
s_fbSeqControl(
	i_bReqStart	:= i_bReqRestartSequence,
	i_rnActSeqStep	:= s_eSeq,
	i_sActSeqStep	:= TO_STRING(s_eSeq));

//The CASE statement
CASE s_eSeq OF
	E_Test_Seq.Idle:
    		;
    	E_Test_Seq.Start:
    		;
...
...
    	E_Test_Seq.Ready:
    		;
    	E_Test_Seq.Error:
    		;
END_CASE

// Update
s_fbSeqControl.m_Update(TO_STRING(s_eSeq));

// Results
s_bTestReadyResult := s_fbSeqControl.p_bStaReady;
s_bTestErrorResult := s_fbSeqControl.p_bStaError;
```structured-text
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
- Property _p_bStaEntry_ is one cycle active when the step is entered/activated.
- Propery _p_tmSteptime give the active time of a step
___
# Example pseudo code
Note that the sample code is in order as described in 'Best practices'.
## Declarations
```Pascal
VAR_INST
	s_eSeq		: E_Test_Seq;
	s_fbSeqControl	: FB_SeqControl;
END_VAR
```structured-text
## Step enum
```Pascal
{attribute 'qualified_only'}
{attribute 'strict'}
{attribute 'to_string'}
TYPE E_Test_Seq :
(
	Idle		:= c_nSeqIdle,		// Idle step, do nothing
	Start		:= c_nSeqStart,		// First step executed after a start osr of the sequence
	Step2,
	Step3,
	Ready		:= c_nSeqReady,		// Sequence is ready.
	Error		:= c_nSeqError		// Sequence is in error step.
);
END_TYPE
```structured-text
Its important that the enum starts with the steps Idle and Start. Finished with the steps Ready and Error. Use for these steps the standard constants as showed in the example above.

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
	E_Test_Seq.Idle:
		;
	E_Test_Seq.Start:
		IF s_fbSeqControl.p_tmStepTime >= T#1S THEN
			s_fbSeqControl.m_ReqStep(E_Test_Seq.Step2);
		END_IF
		
	E_Test_Seq.Step2:
		IF s_fbSeqControl.p_tmStepTime >= T#2S THEN
			s_fbSeqControl.m_ReqStep(E_Test_Seq.Step3);
		END_IF
		
	E_Test_Seq.Step3:
		IF s_fbSeqControl.p_tmStepTime >= T#1S THEN
			s_fbSeqControl.m_ReqStep(E_Test_Seq.Ready);
		END_IF
		
	E_Test_Seq.Ready:
		;
	E_Test_Seq.Error:
		;
END_CASE

//Update sequencer
s_fbSeqControl.m_Update(TO_STRING(s_eSeq));
```structured-text

## Example of sequence state to local state
```Pascal
s_bTestReadyResult := s_fbSeqControl.p_bStaReady;
s_bTestErrorResult := s_fbSeqControl.p_bStaError;
```structured-text
## Example of sequence state to PackML state complete
```Pascal
s_fbPackML.p_bStateComplete	:= s_fbSeqControl.p_bStaReady;
```structured-text
___
# Calling a method with a subsequencer
It's easy possible to call sub sequencers from a main sequencer. In this case the main sequencer calls in a step another sequencer, in a method, and wait till this subsequencer is finished. When it's finished the main sequencers steps to the next step.

## Example

### Sub sequencer
```Pascal
METHOD PROTECTED _m_SubSequencer : ITF_FB_SeqControl
VAR_INPUT
	i_bReqStart		: BOOL;
END_VAR
VAR_INST
	s_eSeq			: E_Test_Seq;
	s_fbSeqControl		: FB_SeqControl;

	s_bTestError		: BOOL;
	s_bTestReadyResult	: BOOL;
	s_bTestErrorResult	: BOOL;
END_VAR

//Code
IF s_bTestError AND s_eSeq<> E_Test_Seq.Error THEN
	s_fbSeqControl.m_ReqStep(E_Test_Seq.Error);
END_IF

s_fbSeqControl(
	i_bReqStart		:= i_bReqStart, 
	i_rnActSeqStep	:= s_eSeq , 
	i_sActSeqStep	:= TO_STRING(s_eSeq) );

CASE s_eSeq OF
	E_Test_Seq.Idle:
		;
	E_Test_Seq.Start:
		IF s_fbSeqControl.p_tmStepTime >= T#1S THEN
			s_fbSeqControl.m_ReqStep(E_Test_Seq.Step2);
		END_IF
		
	E_Test_Seq.Step2:
		IF s_fbSeqControl.p_tmStepTime >= T#2S THEN
			s_fbSeqControl.m_ReqStep(E_Test_Seq.Step3);
		END_IF
		
	E_Test_Seq.Step3:
		IF s_fbSeqControl.p_tmStepTime >= T#1S THEN
			s_fbSeqControl.m_ReqStep(E_Test_Seq.Ready);
		END_IF
		
	E_Test_Seq.Ready:
		;
	E_Test_Seq.Error:
		;
END_CASE

//Finish and give the sequencer as method result
_m_SubSequencer := s_fbSeqControl.m_getResult(TO_STRING(s_eSeq));
```structured-text
### Main sequencer
```Pascal
PROGRAM P_Test_Seq
VAR
	s_eSeq			: E_Test_Seq;
	s_fbSeqControl		: FB_SeqControl;
	
	s_bTestStart		: BOOL;
	s_bTestError		: BOOL;
	s_bTestReadyResult	: BOOL;
	s_bTestErrorResult	: BOOL;

	s_itfResult		: ITF_FB_SeqControl;
END_VAR

//Code
IF s_bTestError AND s_eSeq<> E_Test_Seq.Error THEN
	s_fbSeqControl.m_ReqStep(E_Test_Seq.Error);
END_IF

s_fbSeqControl(
	i_bReqStart	:= s_bTestStart, 
	i_rnActSeqStep	:= s_eSeq , 
	i_sActSeqStep	:= TO_STRING(s_eSeq) );

CASE s_eSeq OF
	
	E_Test_Seq.Idle:
		;
	E_Test_Seq.Start:
		//Option 1 use an IF-statement to get the Ready state
		//Only 1 state can been tested.
		IF _m_SubSequencer(i_bReqStart := s_fbSeqControl.p_bStaEntry).p_bStaReady THEN
			s_fbSeqControl.m_ReqStep(E_Test_Seq.Step2);
		END_IF
		
	E_Test_Seq.Step2:
		//Option 2 use the m_subSeq method.
		//With this option the two states Ready and Error can been tested
		//Each state can has a different detination step
		//m_SubSeqOnError can also been used. Jumps only on the error state
		//m_SubSeqOnReady can also been used. Jumps only on the ready state
		s_fbSeqControl.m_SubSeq(
			i_itfSubSequencer 	:= _m_SubSequencer(i_bReqStart := s_fbSeqControl.p_bStaEntry),
			i_nOnReady 		:= E_Test_Seq.Step3,
			i_nOnError		:= E_Test_Seq.Error
		);
		
	E_Test_Seq.Step3:
		//Option 3 use the m_subSeq method
		//Use a variable to store the result
		s_itfResult := _m_SubSequencer(i_bReqStart := s_fbSeqControl.p_bStaEntry);

		IF s_itfResult.p_bStaReady THEN
			s_fbSeqControl.m_ReqStep(E_Test_Seq.Ready);
		END_IF
		
	E_Test_Seq.Ready:
		;
	E_Test_Seq.Error:
		;
END_CASE

s_fbSeqControl.m_Update(TO_STRING(s_eSeq),FALSE);

s_bTestReadyResult := s_fbSeqControl.p_bStaReady;
s_bTestErrorResult := s_fbSeqControl.p_bStaError;

```structured-text
___
# Notes

## Entry property
The property p_bStaEntry is one cycle high after changing the step. This can been used to do for example some initialization is a step for example:

```pascal
	E_Test_Seq.Step3:
		IF s_fbSeqControl.p_bStaEntry THEN
			//Restart timer a the beginning of the step
			s_Timer(IN:=FALSE);
		END_IF
		s_Timer(IN:=TRUE);
```structured-text

This property can also been used to trigger a method with a subsequencer. Important is that there is no condition with an IF statement around the method call.

```pascal
	E_Test_Seq.Step3:
		//Do not a this condition. 
		//When this condition is FALSE at the first scan the steps becomes active
		//the trigger is missing. Use an extra state or create another trigger.
		IF s_bCondition THEN
			IF _m_SubSequencer(i_bReqStart := s_fbSeqControl.p_bStaEntry).p_bStaReady THEN
				s_fbSeqControl.m_ReqStep(E_Test_Seq.Step2);
			END_IF
		END_IF
```structured-text

The property entry is updated after calling the main program of FB_SeqControl. When you check the Entry state after the CASE it takes 1 cycle before it's is TRUE.

```pascal
	CASE s_eSeq OF
	...
	END_CASE

	IF s_eSeq = E_Test_Seq.Step3 AND s_fbSeqControl.p_bStaEntry THEN
	//Do something
	END_IF

	//States after changing the step to E_Test_Seq.Step3 in the case are:
	//s_eSeq = E_Test_Seq.Step3, s_fbSeqControl.p_bStaEntry = FALSE
	//s_eSeq = E_Test_Seq.Step3, s_fbSeqControl.p_bStaEntry = TRUE
	//s_eSeq = E_Test_Seq.Step3, s_fbSeqControl.p_bStaEntry = FALSE
```structured-text

## Debugging
The function block FB_SeqControl has a property _s_asSeqStepHistory_. This is an array with information of the last 10 steps of the sequencer.
###Example

<div style="background: #fff3cd; border: 1px solid #ffeaa7; border-radius: 6px; padding: 12px; margin: 16px 0;">
  📷 <strong>Image Reference</strong><br>
  <em>This guide contains visual content from the original documentation.<br>
  Please refer to the TwinCAT project or contact the development team for screenshots.</em>
</div>

The first line is the youngest step. The information is as follow:
- Time and date step is changed in UTC
- Duration previous step
- Previous step name and number
- New step and number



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