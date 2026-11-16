<div style="margin-bottom: 12px;">
  <a href="How-to" style="text-decoration:none;">⬅️ Back to How-to Guides</a>
</div>
<div style="background: linear-gradient(135deg, #667eea 0%, #764ba2 100%); padding: 20px; border-radius: 8px; margin-bottom: 24px; color: white;">
  <h1 style="margin: 0; color: white; font-size: 28px;">📚 write unit tests by example</h1>
  <p style="margin: 8px 0 0 0; opacity: 0.9; font-size: 16px;">Gain Standard Beckhoff Framework - How-to Guide</p>
</div>

<div style="background: #f8f9fa; border-left: 4px solid #28a745; padding: 16px; margin-bottom: 24px;">
  <strong>💡 Quick Navigation</strong><br>
  Use your browser's table of contents (Ctrl+F to search) or the section headers below to quickly jump to specific parts of this guide.
</div>

<div style="max-width: 900px; font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif; line-height: 1.6;">

___
## Table Of Contents

- [How to write unit tests by example](#how-to-write-unit-tests-by-example)
  - [Introduction](#introduction)
  - [The test program](#the-test-program)
  - [The test suite base](#the-test-suite-base)
  - [A suite for a control module](#a-suite-for-a-control-module)
    - [The reset](#the-reset)
    - [A test that waits](#a-test-that-waits)
    - [A test with phases](#a-test-with-phases)
  - [Asserting a position](#asserting-a-position)
    - [A position reached through feedback](#a-position-reached-through-feedback)
    - [A delay checked from both sides](#a-delay-checked-from-both-sides)
  - [A suite of single-cycle tests](#a-suite-of-single-cycle-tests)
___

# How to write unit tests by example

> [!NOTE]
> **Unit testing guides**
> 1. [How to set up TcUnit](/How-to/How-to-set-up-TcUnit) — *how do I do it?* Install TcUnit, create the test project, run the tests.
> 2. [How to write unit tests](/How-to/How-to-write-unit-tests) — *what are the conventions?* The structure and naming every GSBF test follows.
> 3. [How to design good unit tests](/How-to/How-to-design-good-unit-tests) — *how do I write good ones?* What to cover, how to handle time, what to assert.
> 4. [How to write unit tests by example](/How-to/How-to-write-unit-tests-by-example) — complete suites to copy from. **You are here.**

## Introduction

This page shows complete test suites that follow every convention. Copy them as a starting point. The valve suites are taken from the tests of `CM_Valve` in GSBF_Common; the range suite tests the function `F_bInRange` from the same library.

Each object is shown as its declaration followed by its implementation, the way TwinCAT shows them.

___

## The test program

`MAIN` declares an instance of every test suite and runs them:

```pascal
PROGRAM MAIN
VAR
	s_tsValveMovement : TS_Valve_Movement;
	s_tsValveStaPos : TS_Valve_StaPos;
	s_tsInRangeValues : TS_InRange_Values;
END_VAR
```

```pascal
TcUnit.RUN();
```

___

## The test suite base

Every suite extends `TS_Base`:

```pascal
FUNCTION_BLOCK TS_Base EXTENDS TcUnit.FB_TestSuite
VAR
	s_sCurrentTest : T_MaxString; // Current test, as determined by _m_Init
END_VAR
```

Method `_m_Init`:

```pascal
METHOD PROTECTED _m_Init : BOOL
VAR_INPUT
	i_sTestName : T_MaxString;
END_VAR
VAR_OUTPUT
	q_bFirstCycle : BOOL;
END_VAR
```

```pascal
// Get the go-ahead from FB_TestSuite to run the current test
_m_Init := TEST_ORDERED(i_sTestName);

// If this test is active, update current test and determine if it is the first cycle.
IF _m_Init THEN
	q_bFirstCycle := i_sTestName <> s_sCurrentTest;
	s_sCurrentTest := i_sTestName;
END_IF
```

___

## A suite for a control module

`TS_Valve_Movement` holds one valve, a baseline to reset it to, and an alias for the ON output:

```pascal
FUNCTION_BLOCK TS_Valve_Movement EXTENDS TS_Base
VAR
	s_cmValve : CM_Valve;
	s_refOutputOn : REFERENCE TO BOOL;
END_VAR
VAR CONSTANT
	c_cmValveBase : CM_Valve := ();
END_VAR
```

The body assigns the alias and calls the tests, in execution order:

```pascal
s_refOutputOn REF= s_cmValve.s_fbHardware.s_fbVvOn.Q_bOut;

t_Hw_VvOn_TRUE_When_Valve_m_On();
t_m_Release_TRUE_When_p_bReqEnable_FALSE();
```

### The reset

The `_m_Init` override resets the valve and the simulated feedback on the first cycle of every test:

```pascal
METHOD PROTECTED _m_Init : BOOL
VAR_INPUT
	i_sTestName : T_MaxString;
END_VAR
VAR_OUTPUT
	q_bFirstCycle : BOOL;
END_VAR
```

```pascal
_m_Init := SUPER^._m_Init(i_sTestName, q_bFirstCycle => q_bFirstCycle);

IF _m_Init AND q_bFirstCycle THEN

	// Reset local instance of the valve
	s_cmValve := c_cmValveBase;

	// Reset the simulated feedback
	WRITE_PROTECTED_BOOL(ADR(s_cmValve.s_fbHardware.s_fbFbOn.I_bIn), FALSE);
	WRITE_PROTECTED_BOOL(ADR(s_cmValve.s_fbHardware.s_fbFbOff.I_bIn), FALSE);
END_IF
```

### A test that waits

The test asserts the output, which is what its name promises. It does not assert the ON position: that needs feedback, which this test does not simulate.

```pascal
METHOD PRIVATE t_Hw_VvOn_TRUE_When_Valve_m_On
VAR_INST
	s_tonTimer : TON;
END_VAR
```

```pascal
IF NOT _m_Init('t_Hw_VvOn_TRUE_When_Valve_m_On') THEN
	RETURN;
END_IF

s_cmValve(i_bReqEnable := TRUE);
s_cmValve.m_On();

s_tonTimer(IN := TRUE, PT := T#50MS);

IF s_tonTimer.Q THEN
	AssertTrue(s_refOutputOn, 'Output ON should be set after m_On');

	TEST_FINISHED();
END_IF
```

### A test with phases

The valve is first driven to ON, then disabled and released. Step 2 waits for a condition and has a timeout; step 3 waits a fixed time.

```pascal
METHOD PRIVATE t_m_Release_TRUE_When_p_bReqEnable_FALSE
VAR_INST
	s_fbSeqControl : FB_SeqControl;
	s_nStep : INT;
	s_bReleased : BOOL;
END_VAR
```

```pascal
IF NOT _m_Init('t_m_Release_TRUE_When_p_bReqEnable_FALSE') THEN
	RETURN;
END_IF

s_fbSeqControl(
	i_bReqStart := TRUE,
	i_rnActSeqStep := s_nStep,
	i_sActSeqStep := 'n/a');

CASE s_nStep OF
	Param_SequenceControl.c_nSeqIdle :
		// goes to Start

	Param_SequenceControl.c_nSeqStart :
		s_fbSeqControl.m_ReqStep(2);

	2: // Run valve enabled into on
		s_cmValve(i_bReqEnable := TRUE);
		WRITE_PROTECTED_BOOL(ADR(s_cmValve.s_fbHardware.s_fbFbOn.I_bIn), TRUE);
		IF s_cmValve.m_On() THEN
			s_fbSeqControl.m_ReqStep(3);
		ELSIF s_fbSeqControl.p_tmStepTime >= T#50MS THEN
			s_fbSeqControl.m_ReqStep(Param_SequenceControl.c_nSeqError);
		END_IF

	3: // Run valve disabled, and release it
		s_cmValve(i_bReqEnable := FALSE);
		WRITE_PROTECTED_BOOL(ADR(s_cmValve.s_fbHardware.s_fbFbOn.I_bIn), FALSE);
		s_bReleased := s_cmValve.m_Release();
		IF s_fbSeqControl.p_tmStepTime >= T#50MS THEN
			s_fbSeqControl.m_ReqStep(Param_SequenceControl.c_nSeqReady);
		END_IF

	Param_SequenceControl.c_nSeqReady :
		AssertTrue(s_bReleased, 'Valve should be released once disabled');
		TEST_FINISHED();

	Param_SequenceControl.c_nSeqError :
		AssertTrue(FALSE, 'Unit test statemachine ran into error');
		TEST_FINISHED();
END_CASE
```

___

## Asserting a position

`TS_Valve_StaPos` covers the position the valve reports. Its declaration and `_m_Init` override are the same as those of `TS_Valve_Movement`, without the alias. The body:

```pascal
t_p_bStaPosOff_When_m_Off();
t_p_bStaPosOff_Follows_Timer_When_FeedbackOff_Disabled();
```

### A position reached through feedback

The valve only reports OFF once its OFF feedback is present, so the test simulates the feedback first:

```pascal
METHOD PRIVATE t_p_bStaPosOff_When_m_Off
VAR_INST
	s_tonTimer : TON;
END_VAR
```

```pascal
IF NOT _m_Init('t_p_bStaPosOff_When_m_Off') THEN
	RETURN;
END_IF

WRITE_PROTECTED_BOOL(ADR(s_cmValve.s_fbHardware.s_fbFbOff.I_bIn), TRUE);
s_cmValve(i_bReqEnable := TRUE);
s_cmValve.m_Off();

s_tonTimer(IN := TRUE, PT := T#50MS);

IF s_tonTimer.Q THEN
	AssertTrue(s_cmValve.p_bStaPosOff, 'Valve should reach OFF position after m_Off');

	TEST_FINISHED();
END_IF
```

### A delay checked from both sides

With the OFF feedback disabled, the valve reports OFF from a timer that runs for the configured alarm delay, one second by default. The test checks that the position is *not* reported halfway, and *is* reported well after the delay:

```pascal
METHOD PRIVATE t_p_bStaPosOff_Follows_Timer_When_FeedbackOff_Disabled
VAR_INST
	s_tonTimer : TON;
	s_bInitialised : BOOL;
	s_bCheckedBeforeElapsed : BOOL;
END_VAR
```

```pascal
IF NOT _m_Init('t_p_bStaPosOff_Follows_Timer_When_FeedbackOff_Disabled') THEN
	RETURN;
END_IF

IF NOT s_bInitialised THEN
	// No sensor ever supplied - the position must come from the internal timer
	s_cmValve.p_itfConfig.p_itfCfgAlmFeedbackOff.p_bCfgEnable := FALSE;
	s_bInitialised := TRUE;
END_IF

s_cmValve(i_bReqEnable := TRUE);
s_cmValve.m_Off();

s_tonTimer(IN := TRUE, PT := T#2S);

IF s_tonTimer.ET > T#400MS AND s_tonTimer.ET < T#600MS AND NOT s_bCheckedBeforeElapsed THEN
	AssertFalse(
		Condition := s_cmValve.p_bStaPosOff,
		Message := 'Position should not follow the simulated timer before it elapses');
	s_bCheckedBeforeElapsed := TRUE;
END_IF

IF s_tonTimer.ET > T#1S500MS THEN
	AssertTrue(
		Condition := s_cmValve.p_bStaPosOff,
		Message := 'Position should follow the simulated timer once it elapses, with feedback disabled');
	TEST_FINISHED();
END_IF
```

___

## A suite of single-cycle tests

`F_bInRange` returns `TRUE` when a value lies between a minimum and a maximum, boundaries included, and `FALSE` when the range itself is invalid. A function needs no instance and no time to pass, so each test finishes in the cycle it starts and uses `TEST` instead of the init line. The tests cover the normal case, the boundaries and the invalid inputs.

```pascal
FUNCTION_BLOCK TS_InRange_Values EXTENDS TS_Base
```

```pascal
t_TRUE_When_Value_Inside_Range();
t_TRUE_When_Value_On_Boundaries();
t_FALSE_When_Value_Outside_Range();
t_FALSE_When_Minimum_Above_Maximum();
```

```pascal
METHOD PRIVATE t_TRUE_When_Value_Inside_Range
```

```pascal
TEST('t_TRUE_When_Value_Inside_Range');

AssertTrue(
	Condition := F_bInRange(i_fMin := 0, i_fMax := 100, i_fVar := 50),
	Message := '50 should be in range 0..100');

TEST_FINISHED();
```

```pascal
METHOD PRIVATE t_TRUE_When_Value_On_Boundaries
```

```pascal
TEST('t_TRUE_When_Value_On_Boundaries');

AssertTrue(
	Condition := F_bInRange(i_fMin := 0, i_fMax := 100, i_fVar := 0),
	Message := 'Lower boundary 0 should be in range 0..100');
AssertTrue(
	Condition := F_bInRange(i_fMin := 0, i_fMax := 100, i_fVar := 100),
	Message := 'Upper boundary 100 should be in range 0..100');

TEST_FINISHED();
```

```pascal
METHOD PRIVATE t_FALSE_When_Value_Outside_Range
```

```pascal
TEST('t_FALSE_When_Value_Outside_Range');

AssertFalse(
	Condition := F_bInRange(i_fMin := 0, i_fMax := 100, i_fVar := -1),
	Message := '-1 should be out of range 0..100');
AssertFalse(
	Condition := F_bInRange(i_fMin := 0, i_fMax := 100, i_fVar := 101),
	Message := '101 should be out of range 0..100');

TEST_FINISHED();
```

```pascal
METHOD PRIVATE t_FALSE_When_Minimum_Above_Maximum
```

```pascal
TEST('t_FALSE_When_Minimum_Above_Maximum');

AssertFalse(
	Condition := F_bInRange(i_fMin := 100, i_fMax := 0, i_fVar := 50),
	Message := 'An invalid range 100..0 should never contain a value');

TEST_FINISHED();
```


</div>
---
---