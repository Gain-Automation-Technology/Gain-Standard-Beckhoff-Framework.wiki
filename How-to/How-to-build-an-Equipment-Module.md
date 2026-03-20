<div style="margin-bottom: 12px;">
  <a href="How-to" style="text-decoration:none;">⬅️ Back to How-to Guides</a>
</div>
<div style="background: linear-gradient(135deg, #667eea 0%, #764ba2 100%); padding: 20px; border-radius: 8px; margin-bottom: 24px; color: white;">
  <h1 style="margin: 0; color: white; font-size: 28px;">📚 build an Equipment Module</h1>
  <p style="margin: 8px 0 0 0; opacity: 0.9; font-size: 16px;">Gain Standard Beckhoff Framework - How-to Guide</p>
</div>

<div style="background: #f8f9fa; border-left: 4px solid #28a745; padding: 16px; margin-bottom: 24px;">
  <strong>💡 Quick Navigation</strong><br>
  Use your browser's table of contents (Ctrl+F to search) or the section headers below to quickly jump to specific parts of this guide.
</div>

<div style="max-width: 900px; font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif; line-height: 1.6;">

# How to build an equipment module

This guide uses the [**Example Project**](https://github.com/Gain-Automation-Technology/ExampleProject)
in this repository instead of a generic template. The two reference equipment modules are:

- `EM_InfeedConveyor`
- `EM_Lift`

Both are located under:

`Example Project/PLC1/POUs/3_Equipment_Modules`

If you want to add a new equipment module to this project, use one of those modules as your starting point and follow the same wiring pattern through the GVL, unit layer, and `MAIN`.

## Table of contents

- [Project structure](#project-structure)
- [1. Pick a reference module](#1-pick-a-reference-module)
- [2. Create the module folder and POU](#2-create-the-module-folder-and-pou)
- [3. Define module inputs outputs and local members](#3-define-module-inputs-outputs-and-local-members)
- [4. Add DUTs for HMI and communication](#4-add-duts-for-hmi-and-communication)
- [5. Declare the module globally](#5-declare-the-module-globally)
- [6. Wire the module in the unit layer](#6-wire-the-module-in-the-unit-layer)
- [7. Implement the basic methods](#7-implement-the-basic-methods)
- [8. Implement PackML state methods](#8-implement-packml-state-methods)
- [9. Add sequencers where state logic grows](#9-add-sequencers-where-state-logic-grows)
- [10. Run it in simulation](#10-run-it-in-simulation)
- [11. Checklist](#11-checklist)

## Project structure

The Example Project is built in layers:

- `MAIN` calls the top-level managers and the machine unit.
- `GVL_Modules` contains the global instances.
- `UN_Machine` owns the equipment modules and connects them together.
- `EM_InfeedConveyor` and `EM_Lift` contain the actual equipment logic.

Use these files as references:

- `Example Project/PLC1/GVLs/GVL_Modules.TcGVL`
- `Example Project/PLC1/POUs/2_Units/UN_Machine/UN_Machine.TcPOU`
- `Example Project/PLC1/POUs/3_Equipment_Modules/EM_InfeedConveyor/EM_InfeedConveyor.TcPOU`
- `Example Project/PLC1/POUs/3_Equipment_Modules/EM_Lift/EM_Lift.TcPOU`
- `Example Project/PLC1/POUs/MAIN.TcPOU`

## 1. Pick a reference module

Do not start from the old `EM_Template` description. In this repository there is no template module checked in. Start from the module that is closest to your use case:

- Use `EM_InfeedConveyor` when your module is mostly discrete IO, interlocks, alarms, and handshake logic.
- Use `EM_Lift` when your module is motion-heavy and needs startup, homing, and servo stop sequences.

Duplicate the closest module folder, then rename:

- the folder
- the `.TcPOU` file
- any `_DUTs` files that are module-specific
- the function block name
- the HMI struct name
- any sequencer enum names that include the old module name

## 2. Create the module folder and POU

Place the new module under:

`Example Project/PLC1/POUs/3_Equipment_Modules/<YourModule>`

Your function block should extend `FB_EM_PackML_Base`, like the existing examples:

```pascal
FUNCTION_BLOCK EM_MyModule EXTENDS FB_EM_PackML_Base
VAR_INPUT
END_VAR
VAR_OUTPUT
END_VAR
VAR
    s_stHmi : ST_EM_MyModule_Hmi;
END_VAR
```

At the implementation level, keep the main body minimal and call the base:

```pascal
SUPER^();
```

The module-specific behavior belongs in the methods under:

- `Basic`
- `PackML States`
- `Sequencers`

## 3. Define module inputs outputs and local members

Use the declarations in `EM_InfeedConveyor` and `EM_Lift` as the pattern.

Typical members are:

- module handshake inputs and outputs
- HMI structures
- control modules such as `CM_MotorDol`, `CM_Door`, or `CM_ServoAX8000`
- digital or analog IO function blocks
- alarm handlers

Example based on `EM_InfeedConveyor`:

```pascal
VAR_INPUT
    i_stFromLift : ST_CommLiftToInfeed;
END_VAR
VAR_OUTPUT
    q_stToLift : ST_CommInfeedToLift;
END_VAR
VAR
    s_stHmi : ST_EM_InfeedConveyor_Hmi;

    s_cmBelt : CM_MotorDol;
    s_cmHmiBelt : HMI_CM_MotorDol;
    s_cmDoor : CM_Door;

    s_diStartConveyor : FB_DigitalInput;
    s_diEndConveyor : FB_DigitalInput;

    s_fbAlmDoorOpenWithoutPermission : FB_AlarmHandler;
    s_fbAlmUnexpectProductEndConveyor : FB_AlarmHandler;
END_VAR
```

Only declare what the module owns. Shared coordination between equipment modules should stay in explicit communication structs instead of hidden global variables.

## 4. Add DUTs for HMI and communication

The Example Project uses lightweight DUTs to keep the module interface explicit.

### HMI struct

Each module has its own HMI struct in `_DUTs`.

`EM_InfeedConveyor`:

```pascal
TYPE ST_EM_InfeedConveyor_Hmi :
STRUCT
    fbBelt : HMI_CM_MotorDol;
END_STRUCT
END_TYPE
```

`EM_Lift`:

```pascal
TYPE ST_EM_Lift_Hmi :
STRUCT
    fbMotorLift : HMI_CM_Servo;
END_STRUCT
END_TYPE
```

If your module needs manual controls or status on the visualization, add them here.

### Communication structs

The infeed and lift communicate through two DUTs:

- `ST_CommInfeedToLift`
- `ST_CommLiftToInfeed`

Example:

```pascal
TYPE ST_CommInfeedToLift :
STRUCT
    bReqExportProduct : BOOL;
    bBusyWithLift : BOOL;
END_STRUCT
END_TYPE
```

```pascal
TYPE ST_CommLiftToInfeed :
STRUCT
    bAtInfeedPos : BOOL;
    bReadyForReceiving : BOOL;
    bProductReceived : BOOL;
END_STRUCT
END_TYPE
```

If your new equipment module interacts with another module, define a dedicated communication struct pair like this instead of passing many loose booleans around.

## 5. Declare the module globally

In this project, equipment modules are declared in:

`Example Project/PLC1/GVLs/GVL_Modules.TcGVL`

Current pattern:

```pascal
VAR_GLOBAL
    g_unMachine         : UN_Machine;

    g_emInfeedConveyor  : EM_InfeedConveyor;
    g_emLift            : EM_Lift;
END_VAR
```

Add your module here as a global instance. This matches the existing project structure and keeps the unit responsible for calling and connecting modules.

## 6. Wire the module in the unit layer

The real integration point is not `MAIN`. It is `UN_Machine._m_Modules`.

That method:

- calls `SUPER^._m_Modules();`
- calls each equipment module instance from `GVL_Modules`
- passes enable, reset, simulation, PackML parent, and alarm collector parent
- wires the handshake structs between modules

Reference pattern from the Example Project:

```pascal
GVL_Modules.g_emInfeedConveyor(
    i_bReqEnable               := TRUE,
    i_bReqReset                := s_fbAlarmCollector.q_bReqReset,
    i_bStaSafetyOk             := TRUE,
    i_bReqSimulation           := p_bStaSimulation,
    i_itfPackML_Parent         := s_fbPackML,
    i_itfAlarmCollector_Parent := s_fbAlarmCollector,
    i_stFromLift               := GVL_Modules.g_emLift.q_stFromLift);

GVL_Modules.g_emLift(
    i_bReqEnable               := TRUE,
    i_bReqReset                := s_fbAlarmCollector.q_bReqReset,
    i_bStaSafetyOk             := TRUE,
    i_bReqSimulation           := p_bStaSimulation,
    i_itfPackML_Parent         := s_fbPackML,
    i_itfAlarmCollector_Parent := s_fbAlarmCollector,
    i_stToLift                 := GVL_Modules.g_emInfeedConveyor.q_stToLift);
```

When you add a new equipment module, update `UN_Machine._m_Modules` first. That is where the project composes the machine from individual modules.

## 7. Implement the basic methods

The Example Project uses the standard base-method split. Keep that pattern.

### `_m_Init`

Use this for one-time configuration of alarms and defaults. Always call:

```pascal
SUPER^._m_Init();
```

`EM_InfeedConveyor` uses `_m_Init` to configure alarm severity, delay, auto reset, and event entries.

### `_m_Inputs`

Use this for:

- physical IO calls
- mapping communication inputs to local state
- simulation-related input handling if needed

Always call:

```pascal
SUPER^._m_Inputs();
```

In the example, the infeed module executes:

```pascal
s_diStartConveyor();
s_diEndConveyor();
```

### `_m_Modules`

Use this to call all owned control modules and child modules. Always call:

```pascal
SUPER^._m_Modules();
```

In the example:

- `EM_InfeedConveyor` calls `s_cmBelt` and `s_cmDoor`
- `EM_Lift` calls `s_cmMotorLift`

Pass through the common flags consistently:

- enable
- reset
- simulation
- alarm collector parent
- HMI/manual control enable when relevant

### `_m_Alarms`

Use this to evaluate alarm conditions and connect all alarm handlers to the module alarm collector. Always call:

```pascal
SUPER^._m_Alarms();
```

`EM_InfeedConveyor` is the best reference here because it contains real alarm logic:

- door open while the lift is not in position
- unexpected product at end conveyor

### `_m_Hmi`

Use this to expose module controls to the HMI structure.

Example:

```pascal
s_stHmi.fbBelt(
    i_bReqEnableHmiControls:= s_fbPackML.p_eActMode = E_PackML_Mode.Manual,
    i_itfCM_MotorDol:= s_cmBelt);
```

and:

```pascal
s_stHmi.fbMotorLift(
    i_bReqEnableHmiControls:= s_fbPackML.p_eActMode = E_PackML_Mode.Manual,
    i_itfCM_Servo:= s_cmMotorLift,
    i_eCfgMoveAbs:= E_HMI_CM_SERVO_MoveAbsMode_Direction.MoveToModuloPosShortestWay);
```

Use Manual mode as the normal gate for operator commands.

### `_m_Logic`

Add this method when you need calculations or coordination that should run every cycle independent of PackML state details. Keep base logic intact:

```pascal
SUPER^._m_Logic();
```

In this project, most module-specific flow is pushed into sequencers, so `_m_Logic` can stay small.

## 8. Implement PackML state methods

The example modules show the intended state pattern clearly.

### `_m_Starting`

Use this to run startup logic for the current mode.

Both example modules only run their production-start sequencer in `Production` mode:

```pascal
IF i_eActMode = E_PackML_Mode.Production THEN
    _m_Starting := _m_ProductionStarting(i_bCmdRestart := i_bCmdRestart).p_bStaReady;
ELSE
    _m_Starting := TRUE;
END_IF
```

### `_m_Execute`

Use this for the main process logic in the active mode.

Again, both examples only run a dedicated production sequencer in `Production` mode.

### `_m_Stopping` and `_m_Aborting`

Use these to drive the module to a safe passive state.

- `EM_InfeedConveyor` stops the door module.
- `EM_Lift` reuses a dedicated stop-servo sequence.

If your module contains motion, follow the `EM_Lift` approach and create an explicit stop sequence instead of scattering stop logic in multiple states.

## 9. Add sequencers where state logic grows

The Example Project places real process logic in methods under `Sequencers`.

Use a sequencer when a state has more than one or two transitions. That is the pattern used by:

- `EM_InfeedConveyor._m_ProductionStarting`
- `EM_InfeedConveyor._m_ProductionExecute`
- `EM_Lift._m_ProductionStarting`
- `EM_Lift._m_ProductionExecute`
- `EM_Lift._m_SeqStopServos`

All of them use `FB_SeqControl` with:

- a step enum
- `i_bCmdRestart` as the start trigger
- `m_ReqStep(...)` for transitions
- `m_getResult(...)` as the return value to PackML

This is the core pattern:

```pascal
s_fbSeqControl(
    i_bReqStart:= i_bCmdRestart,
    i_rnActSeqStep:= s_eSeq,
    i_sActSeqStep:= TO_STRING(s_eSeq));

CASE s_eSeq OF
    E_EM_MyModule_Seq_ProductionExecute.Idle:
        ;
    E_EM_MyModule_Seq_ProductionExecute.Start:
        ;
    E_EM_MyModule_Seq_ProductionExecute.Ready:
        ;
    E_EM_MyModule_Seq_ProductionExecute.Error:
        ;
END_CASE

_m_MySequence := s_fbSeqControl.m_getResult(TO_STRING(s_eSeq));
```

For handshake-driven modules, `EM_InfeedConveyor` is the better example. For motion startup and controlled stop, use `EM_Lift`.

## 10. Run it in simulation

The Example Project is already configured to run in simulation from `MAIN`:

```pascal
GVL_Modules.g_unMachine(
    i_bReqEnable := TRUE,
    i_bReqReset := GVL_Modules.g_fbMachCtrlsManager.p_bReset,
    i_bReqSimulationOn := TRUE,
    i_itfPackML_StatusManager := GVL_Modules.g_fbPackMLstatusManager,
    i_itfAlarmManager := );
```

That means you can usually validate a new module without hardware if:

- the unit calls the module
- the module handles simulation correctly for its IO and control modules
- startup and execute sequences do not depend on missing physical feedback

If your new module needs simulated sensors or axis feedback, implement that behavior inside the module methods using the same project pattern.

## 11. Checklist

Before considering the module complete, verify all of the following:

- A new folder exists under `3_Equipment_Modules`.
- The FB extends `FB_EM_PackML_Base`.
- The FB body only calls `SUPER^();`.
- All required DUTs exist under `_DUTs`.
- The module is declared in `GVL_Modules`.
- The module is called from `UN_Machine._m_Modules`.
- Parent PackML and parent alarm collector are connected.
- Handshake structs are wired explicitly if the module talks to other modules.
- `_m_Init`, `_m_Inputs`, `_m_Modules`, and `_m_Alarms` call their base methods.
- PackML state methods return a valid completion result.
- Complex state logic is in sequencers, not buried in one long method.
- The module can start in simulation mode from `MAIN`.

## Practical recommendation

If you are building a new module in this repository, the fastest path is usually:

1. Copy `EM_InfeedConveyor` if the module is mostly sensors, doors, motors, and handshakes.
2. Copy `EM_Lift` if the module is mostly servo motion and startup/stop sequences.
3. Rename the DUTs, enums, and FB.
4. Add the instance to `GVL_Modules`.
5. Wire it in `UN_Machine._m_Modules`.
6. Adjust alarms, HMI, and sequencers to the real machine behavior.

</div>

---