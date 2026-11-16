<div style="margin-bottom: 12px;">
  <a href="How-to" style="text-decoration:none;">⬅️ Back to How-to Guides</a>
</div>
<div style="background: linear-gradient(135deg, #667eea 0%, #764ba2 100%); padding: 20px; border-radius: 8px; margin-bottom: 24px; color: white;">
  <h1 style="margin: 0; color: white; font-size: 28px;">📚 set up TcUnit</h1>
  <p style="margin: 8px 0 0 0; opacity: 0.9; font-size: 16px;">Gain Standard Beckhoff Framework - How-to Guide</p>
</div>

<div style="background: #f8f9fa; border-left: 4px solid #28a745; padding: 16px; margin-bottom: 24px;">
  <strong>💡 Quick Navigation</strong><br>
  Use your browser's table of contents (Ctrl+F to search) or the section headers below to quickly jump to specific parts of this guide.
</div>

<div style="max-width: 900px; font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif; line-height: 1.6;">

___
## Table Of Contents

- [How to set up TcUnit](#how-to-set-up-tcunit)
  - [Introduction](#introduction)
  - [How a GSBF test project is laid out](#how-a-gsbf-test-project-is-laid-out)
  - [Step 1: Download TcUnit](#step-1-download-tcunit)
  - [Step 2: Open the solution of the library](#step-2-open-the-solution-of-the-library)
  - [Step 3: Add the TcUnit library to TwinCAT](#step-3-add-the-tcunit-library-to-twincat)
  - [Step 4: Create the test project](#step-4-create-the-test-project)
  - [Step 5: Reference the library under test](#step-5-reference-the-library-under-test)
  - [Step 6: Add TcUnit to the test project](#step-6-add-tcunit-to-the-test-project)
  - [Step 7: Create a test program](#step-7-create-a-test-program)
    - [The test suite base](#the-test-suite-base)
    - [The test suite and MAIN](#the-test-suite-and-main)
  - [Step 8: Write a first test](#step-8-write-a-first-test)
  - [Step 9: Activate the configuration](#step-9-activate-the-configuration)
  - [Step 10: View the test results](#step-10-view-the-test-results)
  - [🔧 Troubleshooting](#-troubleshooting)
    - [TcUnit is not listed among the libraries](#tcunit-is-not-listed-among-the-libraries)
    - [The library under test is not listed between square brackets](#the-library-under-test-is-not-listed-between-square-brackets)
    - [The test suite base class cannot be found](#the-test-suite-base-class-cannot-be-found)
    - [Assert functions are not recognized](#assert-functions-are-not-recognized)
    - [Tests are not executed](#tests-are-not-executed)
    - [The test run never finishes](#the-test-run-never-finishes)
    - [The automated run reports that no results were found](#the-automated-run-reports-that-no-results-were-found)
___

# How to set up TcUnit

> [!NOTE]
> **Unit testing guides**
> 1. [How to set up TcUnit](/How-to/How-to-set-up-TcUnit) — *how do I do it?* Install TcUnit, create the test project, run the tests. **You are here.**
> 2. [How to write unit tests](/How-to/How-to-write-unit-tests) — *what are the conventions?* The structure and naming every GSBF test follows.
> 3. [How to design good unit tests](/How-to/How-to-design-good-unit-tests) — *how do I write good ones?* What to cover, how to handle time, what to assert.
> 4. [How to write unit tests by example](/How-to/How-to-write-unit-tests-by-example) — complete suites to copy from.

## Introduction

TcUnit is an open-source unit test framework for Beckhoff TwinCAT 3. With TcUnit you can write automated tests for PLC code, which improves the quality and reliability of the software.

This guide is written for TwinCAT 3.1 build 4026 and TcUnit 1.3.1.

___

## How a GSBF test project is laid out

The tests of a library do not live in the library itself. They live in a separate PLC project, inside its own TwinCAT XAE project (`.tsproj`), in the solution of the library under test. The test project references the library as a *project*, not as an installed library, so the tests always run against the code in the solution.

```text
GSBF_Common.sln
├── GSBF_Common               (library project, .tspproj)
└── TcUnitTests               (XAE project, .tsproj)
    └── Tests                 (PLC project)
        ├── References
        │   ├── [GSBF_Common] (the library project, by project reference)
        │   └── TcUnit
        ├── TS_Base
        ├── Valve
        │   ├── TS_Valve_Movement
        │   └── TS_Valve_Alarm
        ├── MAIN
        └── PlcTask
```

The automated test run depends on this layout: the `test_solution` workflow only runs tests for a solution that contains a `.tsproj`, and skips the solution otherwise.

___

## Step 1: Download TcUnit

1. Open the TcUnit GitHub page:
   <https://github.com/tcunit/TcUnit>

2. Click on **Releases**.

3. Download the **.library** file of the most recent release.

___

## Step 2: Open the solution of the library

1. Start the TwinCAT XAE Shell.
2. Open the solution of the library you want to test, for example `GSBF_Common.sln`.

___

## Step 3: Add the TcUnit library to TwinCAT

1. Click on **PLC** in the top bar of the TwinCAT shell.
2. Open the **TwinCAT Library Repository**.
3. Choose **Install**.
4. Select the **.library** file from the downloaded TcUnit release.

After that, the library is available for all TwinCAT projects.

> [!NOTE]
> TcUnit is installed from its **.library** file. The GSBF libraries themselves are installed differently, through the Gain package feed — see [How to use Gain TwinCAT package feed](/How-to/How-to-use-Gain-TwinCAT-package-feed).

___

## Step 4: Create the test project

Skip this step if the solution already has a test project.

1. Right-click the solution and add a new **TwinCAT XAE Project**.
2. In that project, add a **Standard PLC Project**, for example `Tests`.

___

## Step 5: Reference the library under test

The test project uses the library project in the same solution as a library. This is available from TwinCAT 3.1 build 4026.

1. Open the properties of the library project and check that **Title**, **Version** and **Company** are filled in.
2. Check the box **Allow referencing the project as library** and save.
3. In the test project, right-click **References** and choose **Add Library**.
4. Select the library project. A project that can be referenced is shown between square brackets, for example `[GSBF_Common]`.
5. Add the library.

Changes to the library are immediately available in the test project; there is nothing to install.

> [!IMPORTANT]
> Do not reference the *installed* version of the library under test. The tests would then run against whatever version happens to be installed on the machine, not against the code in the solution. The reference must show the square brackets.

___

## Step 6: Add TcUnit to the test project

1. In the test project, right-click **References**.
2. Choose **Add Library**.
3. Search for **TcUnit** and select it.
4. Add the library.
5. Check under **References** that the TcUnit library is visible.

Then enable the xUnit result file, which the automated test run downloads and evaluates:

1. Select **TcUnit** in the Library Manager and open its **parameter list**.
2. Set `XUNITENABLEPUBLISH` to `TRUE`.

Without it the tests still run locally, but the automated run finds no results and fails.

___

## Step 7: Create a test program

1. In the test project, create a folder per component under test, such as `Valve`.
2. Add the test suite base `TS_Base` (see below). Every GSBF test suite extends it.
3. Create a function block per test suite that extends `TS_Base`; this is where the tests go.
4. Add an instance of every test suite to `MAIN`, and call `TcUnit.RUN()`.

### The test suite base

`TS_Base` extends TcUnit's `FB_TestSuite` with one method, `_m_Init`, which every test calls first. It tells TcUnit the test is ordered, and reports whether the test is on its first cycle so the suite can reset its state.

Declaration:

```pascal
FUNCTION_BLOCK TS_Base EXTENDS TcUnit.FB_TestSuite
VAR
	s_sCurrentTest : T_MaxString; // Current test, as determined by _m_Init
END_VAR
```

The body is empty. Add the method `_m_Init`:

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

> [!NOTE]
> `TS_Base` currently lives in each test project. Copy it from an existing test project, such as the one in GSBF_Common, or from the code above.

### The test suite and MAIN

The declaration and implementation of a test suite look like this:

```pascal
FUNCTION_BLOCK TS_Example EXTENDS TS_Base
```

```pascal
t_FirstTest();
```

`MAIN` holds an instance of every test suite and calls `TcUnit.RUN()`:

```pascal
PROGRAM MAIN
VAR
	s_tsExample : TS_Example;
END_VAR
```

```pascal
TcUnit.RUN();
```

> [!IMPORTANT]
> The test suite instances are only declared, never called. A test suite registers itself with TcUnit when it is instantiated, and `TcUnit.RUN()` executes all registered suites.

`TcUnit.RUN()` runs all test suites **in parallel**: every suite is called in every PLC cycle until it is finished. This is fine as long as each suite holds its own instances. When suites share state — a global variable, or hardware — use `TcUnit.RUN_IN_SEQUENCE()` instead, which runs the suites one after the other.

Make sure that **MAIN** is added to the **PlcTask**.

___

## Step 8: Write a first test

Add a private method to `TS_Example` for each test. Each test starts with the `_m_Init` line and ends with `TEST_FINISHED`.

Declaration:

```pascal
METHOD PRIVATE t_FirstTest
VAR
	t_bActualValue : BOOL;
END_VAR
```

Implementation:

```pascal
IF NOT _m_Init('t_FirstTest') THEN
	RETURN;
END_IF

t_bActualValue := TRUE;

AssertTrue(t_bActualValue, 'ActualValue is not TRUE');

TEST_FINISHED();
```

When an assert needs more than one line, use the argument names:

```pascal
AssertEquals_BOOL(
	Expected := TRUE,
	Actual := t_bActualValue,
	Message := 'ActualValue is not TRUE');
```

Finally, call the test from the body of the test suite, so it runs as part of the suite:

```pascal
t_FirstTest();
```

___

## Step 9: Activate the configuration

Activate the configuration of the test project and run the PLC on whichever target you are used to — a local runtime, a TwinCAT/BSD device or any other test PLC. TcUnit does not need a specific target; the tests run wherever the PLC runs.

> [!NOTE]
> The solution now holds two TwinCAT projects. Activate the XAE project of the tests, not the library.

___

## Step 10: View the test results

**Locally**, TcUnit reports the test results via the error list: one line per failed assert with its message, and a summary with the number of test suites, tests and failures once all suites have finished.

**In the automated run**, the `test_solution` workflow activates the test project on the test PLC, waits until TcUnit has written the xUnit result file, downloads it and reports the results in the run summary: the totals, and a table of the failed tests with their messages. The run fails when a test fails, or when no result file appears within the maximum wait time.

> [!TIP]
> With TcUnit running, see [How to write unit tests](/How-to/How-to-write-unit-tests) for the conventions used across the GSBF libraries, and [How to design good unit tests](/How-to/How-to-design-good-unit-tests) for writing tests that are worth having.

___

## 🔧 Troubleshooting

### TcUnit is not listed among the libraries

Check whether the library has been installed correctly in the TwinCAT Library Repository.

### The library under test is not listed between square brackets

Check that **Allow referencing the project as library** is checked in the properties of the library project, and that title, version and company are filled in.

### The test suite base class cannot be found

Check whether the TcUnit library has actually been added to the test project — `FB_TestSuite` comes from it — and whether `TS_Base` is part of the test project.

### Assert functions are not recognized

Check whether the correct namespace and library version are being used.

### Tests are not executed

Check whether:

- MAIN calls `TcUnit.RUN()` and is added to the PlcTask;
- The test is called from the body of its test suite;
- All tests start with the `_m_Init` line and end with `TEST_FINISHED`.

### The test run never finishes

A test that never calls `TEST_FINISHED` keeps its suite, and the whole run, waiting. Look for a test whose condition is never met — typically a timer declared in `VAR` instead of `VAR_INST`, or a sequence step without a timeout.

### The automated run reports that no results were found

Check that `XUNITENABLEPUBLISH` is set to `TRUE` in the TcUnit parameter list, and that all tests finish within the maximum wait time of the run.


</div>
---
---