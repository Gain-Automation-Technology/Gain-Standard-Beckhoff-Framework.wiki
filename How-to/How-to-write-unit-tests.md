<div style="margin-bottom: 12px;">
  <a href="How-to" style="text-decoration:none;">⬅️ Back to How-to Guides</a>
</div>
<div style="background: linear-gradient(135deg, #667eea 0%, #764ba2 100%); padding: 20px; border-radius: 8px; margin-bottom: 24px; color: white;">
  <h1 style="margin: 0; color: white; font-size: 28px;">📚 write unit tests</h1>
  <p style="margin: 8px 0 0 0; opacity: 0.9; font-size: 16px;">Gain Standard Beckhoff Framework - How-to Guide</p>
</div>

<div style="background: #f8f9fa; border-left: 4px solid #28a745; padding: 16px; margin-bottom: 24px;">
  <strong>💡 Quick Navigation</strong><br>
  Use your browser's table of contents (Ctrl+F to search) or the section headers below to quickly jump to specific parts of this guide.
</div>

<div style="max-width: 900px; font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif; line-height: 1.6;">

___
## Table Of Contents

- [How to write unit tests](#how-to-write-unit-tests)
  - [Introduction](#introduction)
  - [Rules at a glance](#rules-at-a-glance)
  - [1. One suite per behavior area](#1-one-suite-per-behavior-area)
  - [2. Tests are private methods named after what they prove](#2-tests-are-private-methods-named-after-what-they-prove)
  - [3. Open with the init line, close with the finish](#3-open-with-the-init-line-close-with-the-finish)
    - [Independent single-cycle tests may use TEST](#independent-single-cycle-tests-may-use-test)
  - [4. The suite body calls each test once, in execution order](#4-the-suite-body-calls-each-test-once-in-execution-order)
  - [5. Reset test suite state in the init override](#5-reset-test-suite-state-in-the-init-override)
  - [6. Keep cross-cycle state in instance variables](#6-keep-cross-cycle-state-in-instance-variables)
  - [7. Pass values to asserts directly](#7-pass-values-to-asserts-directly)
  - [8. Multi-line calls use named arguments](#8-multi-line-calls-use-named-arguments)
  - [9. Write assert messages at the call site](#9-write-assert-messages-at-the-call-site)
  - [10. Build state machine tests out of steps](#10-build-state-machine-tests-out-of-steps)
  - [Putting it together](#putting-it-together)
___

# How to write unit tests

> [!NOTE]
> **Unit testing guides**
> 1. [How to set up TcUnit](/How-to/How-to-set-up-TcUnit) — *how do I do it?* Install TcUnit, create the test project, run the tests.
> 2. [How to write unit tests](/How-to/How-to-write-unit-tests) — *what are the conventions?* The structure and naming every GSBF test follows. **You are here.**
> 3. [How to design good unit tests](/How-to/How-to-design-good-unit-tests) — *how do I write good ones?* What to cover, how to handle time, what to assert.
> 4. [How to write unit tests by example](/How-to/How-to-write-unit-tests-by-example) — complete suites to copy from.

## Introduction

These are the conventions for unit tests in the GSBF libraries. They exist so that any test suite reads like every other one: the same structure, the same names, the same place to look for state. Follow them even where a different style would work equally well.

The general [Gain naming conventions](../Gain-PLC-Standard/PLC-naming-conventions.md) apply to test code as well; this guide only adds what is specific to tests.

___

## Rules at a glance

All rules of this guide, as one list to check a test against, are in [PLC unit test conventions](../Gain-PLC-Standard/PLC-unit-test-conventions.md).

___

## 1. One suite per behavior area

A test suite is named `TS_<Component>_<Area>` and extends `TS_Base`. Take the component's own name and replace its prefix — `CM_Valve` becomes `TS_Valve_...` — then split the tests by the behavior they cover, not by method: `TS_Valve_Movement`, `TS_Valve_Alarm`, `TS_Valve_StaPos`.

```pascal
FUNCTION_BLOCK TS_Valve_Movement EXTENDS TS_Base
VAR
	s_cmValve : CM_Valve;
END_VAR
VAR CONSTANT
	c_cmValveBase : CM_Valve := ();
END_VAR
```

A suite per area keeps each suite short, and a failing suite points straight at the behavior that broke.

Each suite holds its own instance of the component under test. Suites run in parallel (see [How to set up TcUnit](/How-to/How-to-set-up-TcUnit#the-test-suite-and-main)), so two suites must never share an instance.

> [!TIP]
> Suggested, not required: next to the instance of the component under test, declare a `VAR CONSTANT` baseline of the same type, as above. Resetting the component in [convention 5](#5-reset-test-suite-state-in-the-init-override) is then a single assignment.

___

## 2. Tests are private methods named after what they prove

A test method is `PRIVATE` and named `t_<Expected>_When_<Condition>`:

```pascal
METHOD PRIVATE t_Hw_VvOn_TRUE_When_Valve_m_On
```

The rest of the name is the specification: when the test fails, the name alone should tell you what broke — the assert message adds detail, it does not carry the meaning. Some more examples:

- `t_Motor_Start_When_Enable_Is_TRUE`
- `t_Temperature_Alarm_When_Value_Exceeds_Maximum`
- `t_p_bStaPosOff_TRUE_When_StateOnError_CLOSE_On_Error`

Generic names such as `Test1` or `CheckFunction` say nothing and are not acceptable.

> [!NOTE]
> The `t_` prefix is a deliberate exception to the [naming conventions](../Gain-PLC-Standard/PLC-naming-conventions.md#object-extension-prefixes), which would make a private method `_m_`. It marks the method as a test at a glance, and keeps tests apart from the helper methods of a suite, such as `_m_Init`.

___

## 3. Open with the init line, close with the finish

```pascal
IF NOT _m_Init('t_Hw_VvOn_TRUE_When_Valve_m_On') THEN
	RETURN;
END_IF
```

This is the test's initialization line. `_m_Init` comes from `TS_Base` and builds on TcUnit's `TEST_ORDERED`, which runs the tests of a suite one at a time, in the order they are called — hence the `RETURN`: every other test leaves immediately until its turn comes. While it is a test's turn, TcUnit keeps calling the method every cycle, which is what lets a test span as many cycles as it needs.

The string is not the method name; it is the identifier TcUnit uses to track the test across cycles. Write it identical to the method name, and keep it unique within the suite — two tests sharing an identifier interfere with each other.

Call `TEST_FINISHED()` once, on the cycle the test reaches its conclusion. Without it the suite never moves on.

### Independent single-cycle tests may use TEST

A test that needs no suite state and finishes in the cycle it starts — a function called with fixed inputs, for example — may use TcUnit's `TEST` instead of the init line:

```pascal
TEST('t_TRUE_When_Value_On_Boundaries');

AssertTrue(
	Condition := F_bInRange(i_fMin := 0, i_fMax := 100, i_fVar := 0),
	Message := 'Lower boundary 0 should be in range 0..100');

TEST_FINISHED();
```

`TEST` and the init line can be combined in one suite. The tests started with `TEST` then run from the first cycle, every cycle, *alongside* the ordered tests; the ordered tests still run one at a time, and the suite is finished once all tests have called `TEST_FINISHED()`. Because of that, a `TEST` test:

- must not touch the instances of the suite — an ordered test is using them at the same time, and `_m_Init` resets them;
- gets no reset from `_m_Init`, so it initializes everything itself, in its own `VAR` or `VAR_INST`.

When in doubt, use the init line.

___

## 4. The suite body calls each test once, in execution order

```pascal
t_No_Movement_When_p_bReqEnable_FALSE();
t_Hw_VvOn_TRUE_When_Valve_m_On();
t_m_On_m_Off_FALSE_When_m_Release();
```

The order of the calls is the order the ordered tests run in. Nothing else in the body: no conditions, no shared setup. A `REFERENCE TO` alias for a deeply nested signal (see [convention 7](#7-pass-values-to-asserts-directly)) is the one exception: it is assigned at the top of the body, before the calls.

___

## 5. Reset test suite state in the init override

Every test must start from a known state, and this is where that happens. Override `_m_Init`, delegate to `SUPER^`, and reset everything the tests of the suite share. The output `q_bFirstCycle` reports whether the current test is on its first PLC cycle, so the reset happens once per test.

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

What it contains follows from what the suite holds. Here the baseline from [convention 1](#1-one-suite-per-behavior-area) resets the valve completely, and the simulated hardware inputs are cleared.

Tests should **never** depend on previous tests to clean up after themselves.

___

## 6. Keep cross-cycle state in instance variables

Tests run over many PLC cycles, so anything that must survive between cycles — timers, sequencers, one-shot flags — belongs in `VAR_INST`, prefixed `s_`. Use `VAR` only for values computed and consumed within a single cycle, prefixed `t_`, as the [naming conventions](../Gain-PLC-Standard/PLC-naming-conventions.md#scope-prefixes) prescribe for temporary variables.

```pascal
METHOD PRIVATE t_Hw_VvOn_TRUE_When_Valve_m_On
VAR_INST
	s_tonTimer : TON;
END_VAR
```

A `TON` in `VAR` restarts every cycle and never elapses — that mistake shows up as a test that simply never finishes.

___

## 7. Pass values to asserts directly

Read the value at the assert:

```pascal
AssertTrue(s_cmValve.p_bStaPosOff, 'Valve should reach OFF position after m_Off');
```

Do not copy it into a local first. Two cases are not copies, and are fine:

- A value that is produced in one cycle and asserted in a later one, such as the result of a method call in a sequence step. It has to be stored, in `VAR_INST`.
- A `REFERENCE TO` alias for a deeply nested signal, declared in the suite and assigned at the top of its body:

```pascal
s_refOutputOn REF= s_cmValve.s_fbHardware.s_fbVvOn.Q_bOut;
```

___

## 8. Multi-line calls use named arguments

When a call does not fit on one line, name every argument:

```pascal
AssertEquals(
	Expected := E_Alarm_Severity.None,
	Actual := s_cmValve.p_eAlarmState,
	Message := 'No alarm expected while simulation is active');
```

Single-line calls may stay positional. The same applies to any other call you wrap, such as `FB_SeqControl`.

___

## 9. Write assert messages at the call site

The message is an argument, not a variable:

```pascal
AssertFalse(s_refOutputOn, 'Output ON should stay FALSE while simulation is active');
```

Never stage it in a local first. A message that is too long for the line is a reason to wrap the call (see [convention 8](#8-multi-line-calls-use-named-arguments)), not to move the text elsewhere.

___

## 10. Build state machine tests out of steps

A test that has to reach a state before it can judge anything is driven by `FB_SeqControl`, with one `CASE` branch per step:

- **Idle** — passes straight to the start step.
- **Start** — test-specific initialization (the suite reset has already happened in `_m_Init`), then requests the first action step.
- **Action steps** — set inputs, simulate sensors, and check the condition that moves the sequence on.
- **Ready** — the assert or asserts, then `TEST_FINISHED()`.
- **Error** — assert `FALSE` with a clear message, then `TEST_FINISHED()`. Indicates that the sequence did not behave as intended.

Every step that waits for a condition gets a timeout into the error step. **Always**: without it a step that never satisfies its condition hangs the whole suite instead of reporting a failure. A step that only waits a fixed time ends by itself and needs no timeout.

Declaration:

```pascal
METHOD PRIVATE t_m_Release_TRUE_When_p_bReqEnable_FALSE
VAR_INST
	s_fbSeqControl : FB_SeqControl;
	s_nStep : INT;
	s_bReleased : BOOL;
END_VAR
```

Implementation:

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

	2: // Run valve enabled into on; waits for a condition, so it has a timeout
		s_cmValve(i_bReqEnable := TRUE);
		WRITE_PROTECTED_BOOL(ADR(s_cmValve.s_fbHardware.s_fbFbOn.I_bIn), TRUE);
		IF s_cmValve.m_On() THEN
			s_fbSeqControl.m_ReqStep(3);
		ELSIF s_fbSeqControl.p_tmStepTime >= T#50MS THEN
			s_fbSeqControl.m_ReqStep(Param_SequenceControl.c_nSeqError);
		END_IF

	3: // Run valve disabled, and release it; waits a fixed time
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

The ready and error steps are the only places where the result is decided.

___

## Putting it together

[How to write unit tests by example](/How-to/How-to-write-unit-tests-by-example) shows complete suites that follow every convention above: the declaration, the body, the `_m_Init` override and several kinds of test.


</div>
---
---