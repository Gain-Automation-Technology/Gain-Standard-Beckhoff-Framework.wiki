<div style="margin-bottom: 12px;">
  <a href="How-to" style="text-decoration:none;">⬅️ Back to How-to Guides</a>
</div>
<div style="background: linear-gradient(135deg, #667eea 0%, #764ba2 100%); padding: 20px; border-radius: 8px; margin-bottom: 24px; color: white;">
  <h1 style="margin: 0; color: white; font-size: 28px;">📚 design good unit tests</h1>
  <p style="margin: 8px 0 0 0; opacity: 0.9; font-size: 16px;">Gain Standard Beckhoff Framework - How-to Guide</p>
</div>

<div style="background: #f8f9fa; border-left: 4px solid #28a745; padding: 16px; margin-bottom: 24px;">
  <strong>💡 Quick Navigation</strong><br>
  Use your browser's table of contents (Ctrl+F to search) or the section headers below to quickly jump to specific parts of this guide.
</div>

<div style="max-width: 900px; font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif; line-height: 1.6;">

___
## Table Of Contents

- [How to design good unit tests](#how-to-design-good-unit-tests)
  - [Introduction](#introduction)
  - [Checklist](#checklist)
  - [Cover normal, boundary and error scenarios](#cover-normal-boundary-and-error-scenarios)
  - [Execute every logical path](#execute-every-logical-path)
  - [Test the error handling](#test-the-error-handling)
  - [Test one behavior per test](#test-one-behavior-per-test)
  - [Keep tests independent](#keep-tests-independent)
  - [Make tests reproducible](#make-tests-reproducible)
  - [Account for cyclic behavior](#account-for-cyclic-behavior)
  - [Keep the suite fast](#keep-the-suite-fast)
  - [Make the test readable](#make-the-test-readable)
  - [Let time pass with a timer, not a cycle count](#let-time-pass-with-a-timer-not-a-cycle-count)
  - [Check the negative before the positive](#check-the-negative-before-the-positive)
  - [Use a sequencer only when the scenario has phases](#use-a-sequencer-only-when-the-scenario-has-phases)
  - [Simulate the hardware, not the logic](#simulate-the-hardware-not-the-logic)
  - [Assert the property you actually care about](#assert-the-property-you-actually-care-about)
  - [Say when a test documents intent rather than behavior](#say-when-a-test-documents-intent-rather-than-behavior)
  - [Make failures diagnosable](#make-failures-diagnosable)
___

# How to design good unit tests

> [!NOTE]
> **Unit testing guides**
> 1. [How to set up TcUnit](/How-to/How-to-set-up-TcUnit) — *how do I do it?* Install TcUnit, create the test project, run the tests.
> 2. [How to write unit tests](/How-to/How-to-write-unit-tests) — *what are the conventions?* The structure and naming every GSBF test follows.
> 3. [How to design good unit tests](/How-to/How-to-design-good-unit-tests) — *how do I write good ones?* What to cover, how to handle time, what to assert. **You are here.**
> 4. [How to write unit tests by example](/How-to/How-to-write-unit-tests-by-example) — complete suites to copy from.

## Introduction

A good unit test verifies one specific part of the PLC software and runs automatically. A test that follows every convention can still be a bad test: it can pass for the wrong reason, fail intermittently, or prove something nobody cares about. This guide collects the judgement calls — what to cover, how to let time pass, and what is worth asserting.

The binding rules on structure and naming are in [How to write unit tests](/How-to/How-to-write-unit-tests). Everything here is advice: apply it where it fits.

___

## Checklist

Before adding a test, verify that:

- [ ] The test verifies one specific behavior.
- [ ] Normal scenarios, boundary values and error scenarios have been covered.
- [ ] Every logical branch is executed at least once.
- [ ] The test is independent of the other tests.
- [ ] The test always produces the same result.
- [ ] The input and the expected output are visible in the test itself.
- [ ] PLC-specific behavior, such as timers or state machines, has been included where applicable.
- [ ] The suite still finishes well within its time budget.

___

## Cover normal, boundary and error scenarios

For every component being tested, at least the important scenarios should be verified: normal behavior, boundary values, and error scenarios.

For a function that only accepts values between **0 and 100**, that means testing something like:

- 50 (normal case)
- 0 (lower boundary)
- 100 (upper boundary)
- -1 (invalid input)
- 101 (invalid input)

___

## Execute every logical path

Every path through the software should run at least once — `IF` / `ELSE`, `CASE`, loops, and state transitions. It is not necessary to test every possible combination of conditions, as long as every logical branch is executed at least once.

___

## Test the error handling

A good suite verifies not only that the software works, but what happens when something goes wrong. Depending on the component, check that an alarm is raised, an error code is stored, a reset is performed, or a safe state is reached. For safety-related software this matters more than the happy path.

___

## Test one behavior per test

A test should have one reason to fail. If the name needs an "and", it is two tests.

Several assertions describing that one behavior are fine — after driving a valve into an alarm state you may well assert that the right alarm raised _and_ that the neighbouring ones did not. That is one behavior described precisely. What does not belong together is a test that checks an output, an internal variable and an error code in one go: split it.

___

## Keep tests independent

Tests must never influence one another. Each test initializes what it needs, does not use the result of a previous test, and does not rely on a previous test to clean up.

What tests share is the state of their suite: the instance of the component under test, and the simulated hardware around it. The reset in the `_m_Init` override restores that state before every test, so put every shared variable under that reset. The test's own `VAR_INST` variables need no reset: each test runs once per PLC start.

___

## Make tests reproducible

The same input must always give the same result. Avoid random values, dependencies on other tests, and dependencies on the order tests happen to run in.

Ordered tests do run in a fixed order, but that is so a multi-cycle test can finish before the next one starts — never a reason for one test to leave state behind for another.

___

## Account for cyclic behavior

PLC programs run cyclically, and tests do too. Where it applies, cover timers, delays, state machines, cyclic processing, and recovery after a fault — and check that state transitions happen at the _right time_, not merely that they happen.

Call the component under test in every cycle of the test. A function block only updates its outputs when it is called; a test that stops calling it judges a frozen picture.

___

## Keep the suite fast

Unit tests should execute quickly. As a guideline a complete suite should finish in under **10 seconds**; exceed it only where the waiting time is functionally necessary, such as a movement or a long timer.

Within a suite the ordered tests run one after the other, so every second a test waits is added to the suite. The suites themselves run in parallel, so the whole run takes as long as the slowest suite — and the automated run gives up after its maximum wait time, 60 seconds by default.

Where a delay is configurable, shorten it through the component's own configuration rather than sitting out a production timeout.

___

## Make the test readable

Each test should show which input is used, which output is expected, and why the test exists. Set the inputs first, then perform the action, then verify the result. If that is not obvious from the code, add a short explanation.

___

## Let time pass with a timer, not a cycle count

Gate the assertion on a `TON` rather than counting scans:

```pascal
WRITE_PROTECTED_BOOL(ADR(s_cmValve.s_fbHardware.s_fbFbOff.I_bIn), TRUE);
s_cmValve(i_bReqEnable := TRUE);
s_cmValve.m_Off();

s_tonTimer(IN := TRUE, PT := T#50MS);

IF s_tonTimer.Q THEN
	AssertTrue(s_cmValve.p_bStaPosOff, 'Valve should reach OFF position after m_Off');

	TEST_FINISHED();
END_IF
```

Cycle counts break the moment the task period changes; times do not. Leave margin around the delay you are probing — if the component's alarm delay is one second, assert well after it, not at 1001 ms.

___

## Check the negative before the positive

When the behavior under test is a delay, an assertion that it eventually happens proves very little on its own — a component that reacts instantly passes it too. Assert first that it has _not_ happened yet, inside a window before the delay elapses. With the OFF feedback disabled, the valve reports its OFF position from a timer of one second:

```pascal
METHOD PRIVATE t_p_bStaPosOff_Follows_Timer_When_FeedbackOff_Disabled
VAR_INST
	s_tonTimer : TON;
	s_bInitialised : BOOL;
	s_bCheckedBeforeElapsed : BOOL;
END_VAR
```

```pascal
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

The one-shot flag keeps the check to a single cycle so the result count stays predictable. The complete test is in [How to write unit tests by example](/How-to/How-to-write-unit-tests-by-example#a-delay-checked-from-both-sides).

___

## Use a sequencer only when the scenario has phases

A single `TON` is enough for "set it up, wait, assert". Reach for `FB_SeqControl` when the scenario genuinely changes shape over time — drive to ON, swap the feedback, drive to OFF, then assert. The step structure and the mandatory timeout are covered in [the conventions](/How-to/How-to-write-unit-tests#10-build-state-machine-tests-out-of-steps).

___

## Simulate the hardware, not the logic

Drive the component through its real inputs and let it reach its own conclusions. Write the protected I/O directly:

```pascal
WRITE_PROTECTED_BOOL(ADR(s_cmValve.s_fbHardware.s_fbFbOn.I_bIn), TRUE);
```

Configuration that must hold for the whole test goes in a one-shot block at the top, guarded by a flag in `VAR_INST`:

```pascal
IF NOT s_bInitialised THEN
	s_cmValve.p_itfConfig.p_itfCfgAlmFeedbackOff.p_bCfgEnable := FALSE;
	s_bInitialised := TRUE;
END_IF
```

If a test has to reach inside the component and set an internal flag to make something happen, it is testing the implementation rather than the behavior.

___

## Assert the property you actually care about

Prefer the property that expresses the requirement over a proxy for it. If the requirement is "the valve ends up closed", assert `p_bStaPosOff` — not the output that usually causes it, and not an alarm that happens to be raised at the same time.

Where a requirement really is about the intermediate signal, say so in the test name so nobody mistakes it for an end-to-end check: `t_Hw_VvOn_TRUE_When_Valve_m_On` asserts the output, and says so.

___

## Say when a test documents intent rather than behavior

Sometimes the right assertion is one the code does not satisfy yet. Keep the test, and say plainly what it is doing:

```pascal
(* NOTE: this test asserts the intended behavior documented by CM_Valve_Base's
own debug log text ("Close because of disabling"). As of this writing, m_Off()
is guarded by "AND p_bReqEnable", so the internal CLOSE fail-safe call is a
no-op while the module is disabled. If this test fails, that guard is the
reason. *)
```

The next person to see it red then knows whether to fix the component or the test. This is the one place where a long comment earns its keep.

___

## Make failures diagnosable

The message is read by someone who cannot see the code. State what should have happened:

```pascal
AssertTrue(
	Condition := s_cmValve.p_bStaPosOff,
	Message := 'Valve should reach OFF position when StateOnError=CLOSE and an error occurs');
```

"inputs are incorrect" tells that reader nothing. Naming the expectation and the condition that should have produced it usually points straight at the cause.


</div>
---
---