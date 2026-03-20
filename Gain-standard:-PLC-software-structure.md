## Table of contents

- [1. Introduction](#1-introduction)
- [2. Gain PLC software standard](#2-gain-plc-software-standard)
- [3. PLC software structure](#3-plc-software-structure)
- [3.1 Hierarchical layers](#31-hierarchical-layers)
- [3.1.1 Management layer](#311-management-layer)
- [3.1.2 Units](#312-units)
- [3.1.3 Equipment modules](#313-equipment-modules)
- [3.1.4 Control modules](#314-control-modules)
- [3.2 Global area](#32-global-area)
- [3.2.1 Auxiliaries](#321-auxiliaries)
- [3.2.2 Global data](#322-global-data)
- [4. Hierarchical program overview](#4-hierarchical-program-overview)
- [5. Case study based on the Example Project](#5-case-study-based-on-the-example-project)

## 1. Introduction

These are coding guidelines for PLC projects built with the Gain standard. The document is intended as a living reference for software structure, so teams can apply the same architecture across machines and installations.

This Markdown version keeps the original intent of the document but replaces the generic pseudo-code examples with the concrete structure used in the Example Project that is included in this repository.

## 2. Gain PLC software standard

The PLC software structure document is one part of the wider Gain PLC software standard. A complete standard typically includes at least:

- PLC naming convention
- PLC software structure
- PLC coding convention
- PLC version control

This file focuses only on the software structure.

## 3. PLC software structure

The software is built in a structured manner around four hierarchical layers plus a common global area. This architecture follows the PackML and ISA-88 style of decomposition:

- Management layer
- Unit layer
- Equipment module layer
- Control module layer
- Global area

### Figure 1. Hierarchical structure

```mermaid
flowchart TB
    subgraph GA["Global area"]
        GVL["GVL_Modules"]
    end

    subgraph MG["Management functions"]
        PACK["g_fbPackMLstatusManager"]
        HMICTRL["g_fbHmiMachCtrlsManager"]
        MACHCTRL["g_fbMachCtrlsManager"]
    end

    subgraph UN["Units"]
        UM["g_unMachine : UN_Machine"]
    end

    subgraph EM["Equipment modules"]
        INFD["g_emInfeedConveyor"]
        LIFT["g_emLift"]
    end

    subgraph CM["Control modules"]
        BELT["s_cmBelt : CM_MotorDol"]
        DOOR["s_cmDoor : CM_Door"]
        SERVO["s_cmMotorLift : CM_ServoAX8000"]
    end

    GVL --- PACK
    GVL --- HMICTRL
    GVL --- MACHCTRL
    GVL --- UM
    GVL --- INFD
    GVL --- LIFT

    PACK <--> UM
    HMICTRL <--> MACHCTRL
    MACHCTRL <--> UM

    UM --> INFD
    UM --> LIFT

    INFD --> BELT
    INFD --> DOOR
    LIFT --> SERVO
```

### 3.1 Hierarchical layers

Each layer has a clear responsibility and a limited communication scope. The goal is to keep machine logic readable, testable, and reusable.

### 3.1.1 Management layer

The management layer contains functions that affect the overall machine state or shared system behavior. Typical responsibilities are:

- machine start/stop and PackML control
- mode handling
- alarm management
- recipe management
- status aggregation

Rules for the management layer:

- Function blocks are declared and called at the highest level.
- Management functions may access global data directly.
- Management functions should not contain machine-specific process logic that belongs lower in the hierarchy.

#### Example Project example

In the Example Project the management layer is called directly from `MAIN`:

```pascal
GVL_Modules.g_fbPackMLstatusManager();

GVL_Modules.g_fbHmiMachCtrlsManager(
    i_itfMachineControl := GVL_Modules.g_fbMachCtrlsManager);

GVL_Modules.g_fbMachCtrlsManager(
    i_itfModule := GVL_Modules.g_unMachine);
```

This is a good fit for the standard: `MAIN` remains short and only coordinates top-level managers and units.

### 3.1.2 Units

A unit represents a machine or a meaningful machine section with its own state handling. A unit does not implement the detailed physical behavior itself; instead it coordinates the equipment modules below it.

Rules for units:

- Units are declared and called at the highest level.
- Units may communicate with their own children and with other units.
- Detailed device behavior should remain inside equipment modules and control modules.

#### Example Project example

The Example Project has one unit:

- `GVL_Modules.g_unMachine : UN_Machine`

It is called from `MAIN`:

```pascal
GVL_Modules.g_unMachine(
    i_bReqEnable := TRUE,
    i_bReqReset := GVL_Modules.g_fbMachCtrlsManager.p_bReset,
    i_bReqSimulationOn := TRUE,
    i_itfPackML_StatusManager := GVL_Modules.g_fbPackMLstatusManager,
    i_itfAlarmManager := );
```

Inside `UN_Machine`, the actual machine composition happens in `_m_Modules`, where the unit calls its equipment modules and connects the handshake signals between them.

Recommended internal structure for a unit, based on the Example Project:

- `_m_Alarms`
- `_m_Hmi`
- `_m_Logic`
- `_m_Modules`
- PackML state methods such as `_m_Stopped` and `_m_Aborted`
- `m_Main`

### 3.1.3 Equipment modules

Equipment modules contain the functional logic of the machine. An equipment module is responsible for a clear task, such as transfer, lifting, clamping, or checking.

Complex equipment modules may manage child equipment modules or child control modules, but communication must still follow the hierarchy.

Rules for equipment modules:

- An equipment module may only be called by one parent.
- Equipment modules may communicate only with their parent and their children.
- Access to global data should be limited and deliberate.
- Functional behavior belongs here, not in the unit and not in the control module.

#### Example Project examples

The Example Project contains two equipment modules:

- `EM_InfeedConveyor`
- `EM_Lift`

They are declared globally in `GVL_Modules` and called by `UN_Machine`.

`EM_InfeedConveyor` is a good example of a handshake-driven module:

- it owns its own IO
- it owns its own alarms
- it calls its own control modules
- it communicates with the lift through dedicated DUTs

The interface is explicit:

```pascal
VAR_INPUT
    i_stFromLift : ST_CommLiftToInfeed;
END_VAR
VAR_OUTPUT
    q_stToLift : ST_CommInfeedToLift;
END_VAR
```

`EM_Lift` is a good example of a motion-oriented module:

- it owns a servo control module
- it exposes a dedicated HMI struct
- it uses sequencers for startup and safe stop

```pascal
VAR
    s_stHmi : ST_EM_Lift_Hmi;
    s_cmMotorLift : CM_ServoAX8000;
END_VAR
```

Recommended internal structure for an equipment module, based on the Example Project:

- POU body that only calls `SUPER^();`
- `Basic` folder with `_m_Init`, `_m_Inputs`, `_m_Modules`, `_m_Alarms`, `_m_Hmi`
- `PackML States` folder with `_m_Starting`, `_m_Execute`, `_m_Stopping`, `_m_Aborting`
- `Sequencers` folder for state-specific sequences

### 3.1.4 Control modules

A control module is a passive building block for a device such as a motor, valve, or servo axis. A control module does not decide the machine behavior on its own; it is commanded by an equipment module or by another control module.

Rules for control modules:

- A control module may only have one parent.
- Control modules may communicate only with their parent and their children.
- Control modules must not contain machine-specific functional logic.
- Control modules must not act autonomously.
- Control modules should expose generic behavior that is reusable across machines.

#### Example Project examples

The Example Project uses several existing control modules:

- `CM_MotorDol` for the infeed belt
- `CM_Door` for the transfer door
- `CM_ServoAX8000` for the lift axis

These are owned and called by the equipment modules:

```pascal
s_cmBelt(
    i_bReqEnable:= p_bStaEnable,
    i_bReqSimulation:= p_bStaSimulation,
    i_itfAlarmCollector_Parent:= p_itfAlarmCollector);
```

```pascal
s_cmMotorLift(
    i_bReqEnable:= p_bStaEnable,
    i_bReqSimulation:= p_bStaSimulation,
    i_itfAlarmCollector_Parent:= s_fbAlarmCollector,
    i_bEmrStopOk:= TRUE,
    i_fOverride:= 100);
```

The Example Project does not include the source implementation of those control modules, but their usage still demonstrates the intended layering: the equipment module decides *when* to move or stop, the control module decides *how* to execute the generic device behavior.

## 3.2 Global area

The global area is not one of the hierarchical layers. It supports the layers by providing shared functions and shared data where needed.

### 3.2.1 Auxiliaries

Auxiliaries are generic helper functions or function blocks that can be used throughout the application.

Rules for auxiliaries:

- Auxiliaries should be stand-alone.
- Auxiliaries may access global data and other auxiliaries if required.
- An auxiliary should have a single purpose.
- Auxiliaries must not contain machine-specific process logic.

In the Example Project, the base framework and helper blocks such as `FB_SeqControl` and the PackML/alarm framework play this role.

### 3.2.2 Global data

Global data should be used deliberately for shared instances and shared information, not as a shortcut around the hierarchy.

Typical global data can include:

- HMI-facing managers
- alarm tables or alarm managers
- PackML status managers
- top-level unit instances
- globally declared equipment modules

#### Example Project example

`GVL_Modules` is the main global entry point:

```pascal
VAR_GLOBAL
    g_fbMachCtrlsManager    : FB_MachineControlsManager;
    g_fbHmiMachCtrlsManager : FB_HMI_MachineControlsManager_StartStopMode;
    g_fbPackMLstatusManager : FB_PackML_StatusManager;

    g_unMachine             : UN_Machine;

    g_emInfeedConveyor      : EM_InfeedConveyor;
    g_emLift                : EM_Lift;
END_VAR
```

This keeps the top-level instances in one place while still respecting the call hierarchy in `MAIN` and `UN_Machine`.

## 4. Hierarchical program overview

The Example Project maps to the hierarchical model like this:

1. `MAIN` calls the top-level managers and the machine unit.
2. `UN_Machine` coordinates the equipment modules.
3. `EM_InfeedConveyor` and `EM_Lift` implement the machine functionality.
4. Control modules such as `CM_MotorDol`, `CM_Door`, and `CM_ServoAX8000` implement the reusable device behavior.

In concrete terms:

- `MAIN` owns the top-level cycle order.
- `GVL_Modules` stores the global instances.
- `UN_Machine._m_Modules` wires `g_emInfeedConveyor` and `g_emLift` together.
- `EM_InfeedConveyor` exchanges product-transfer handshake data with `EM_Lift`.
- Each equipment module owns its own alarms, HMI structure, and child control modules.

### Figure 2. Hierarchical program overview

```mermaid
flowchart TB
    MAIN["MAIN"]

    subgraph MANAGEMENT["Management layer"]
        PACK["GVL_Modules.g_fbPackMLstatusManager"]
        HMICTRL["GVL_Modules.g_fbHmiMachCtrlsManager"]
        MACHCTRL["GVL_Modules.g_fbMachCtrlsManager"]
    end

    subgraph UNIT["Unit layer"]
        UM["GVL_Modules.g_unMachine"]
    end

    subgraph EQUIP["Equipment module layer"]
        INFD["GVL_Modules.g_emInfeedConveyor"]
        LIFT["GVL_Modules.g_emLift"]
    end

    subgraph CONTROL["Control module layer"]
        BELT["EM_InfeedConveyor.s_cmBelt"]
        DOOR["EM_InfeedConveyor.s_cmDoor"]
        SERVO["EM_Lift.s_cmMotorLift"]
    end

    MAIN --> PACK
    MAIN --> HMICTRL
    MAIN --> MACHCTRL
    MAIN --> UM

    HMICTRL --> MACHCTRL
    MACHCTRL --> UM
    PACK --> UM

    UM --> INFD
    UM --> LIFT

    INFD -->|"q_stToLift : ST_CommInfeedToLift"| LIFT
    LIFT -->|"q_stFromLift : ST_CommLiftToInfeed"| INFD

    INFD --> BELT
    INFD --> DOOR
    LIFT --> SERVO
```

## 5. Case study based on the Example Project

The original Word document ended with a pseudo-code case study. In this repository it is more useful to replace that with the actual Example Project.

### Main program

The main program is intentionally small. It only calls:

- the PackML status manager
- the HMI machine controls manager
- the machine controls manager
- the machine unit

That separation keeps orchestration at the top and functional behavior lower in the hierarchy.

### Management layer

The management layer in the Example Project consists of:

- `g_fbPackMLstatusManager`
- `g_fbHmiMachCtrlsManager`
- `g_fbMachCtrlsManager`

These blocks handle system-level PackML status and machine control requests. The example project does not include a recipe manager, but the structure leaves room for one at this same level.

### Unit layer: `UN_Machine`

`UN_Machine` is responsible for machine-level coordination. In `_m_Modules` it calls the equipment modules and connects their interfaces:

```pascal
GVL_Modules.g_emInfeedConveyor(
    i_bReqEnable := TRUE,
    i_bReqReset := s_fbAlarmCollector.q_bReqReset,
    i_bStaSafetyOk := TRUE,
    i_bReqSimulation := p_bStaSimulation,
    i_itfPackML_Parent := s_fbPackML,
    i_itfAlarmCollector_Parent := s_fbAlarmCollector,
    i_stFromLift := GVL_Modules.g_emLift.q_stFromLift);

GVL_Modules.g_emLift(
    i_bReqEnable := TRUE,
    i_bReqReset := s_fbAlarmCollector.q_bReqReset,
    i_bStaSafetyOk := TRUE,
    i_bReqSimulation := p_bStaSimulation,
    i_itfPackML_Parent := s_fbPackML,
    i_itfAlarmCollector_Parent := s_fbAlarmCollector,
    i_stToLift := GVL_Modules.g_emInfeedConveyor.q_stToLift);
```

This is a strong example of the standard:

- the unit composes the machine
- the equipment modules stay decoupled
- communication is explicit and typed

### Equipment module layer: `EM_InfeedConveyor`

`EM_InfeedConveyor` shows a practical equipment module structure:

- `_m_Init` configures alarm defaults
- `_m_Inputs` reads the start and end sensors
- `_m_Modules` calls the belt and door control modules
- `_m_Alarms` raises conveyor-specific conditions
- `_m_Hmi` exposes manual belt controls
- `_m_Starting` and `_m_Execute` delegate to sequencers

Its communication with the lift is defined through dedicated DUTs:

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

This is preferable to passing separate booleans between modules because the interface remains readable and scalable.

### Equipment module layer: `EM_Lift`

`EM_Lift` shows the motion-oriented variant of an equipment module:

- it owns a servo axis control module
- it exposes lift controls through `ST_EM_Lift_Hmi`
- it uses `_m_ProductionStarting` to home, power on, and move to a start position
- it uses `_m_SeqStopServos` for a safe controlled stop

The HMI interface is lightweight:

```pascal
TYPE ST_EM_Lift_Hmi :
STRUCT
    fbMotorLift : HMI_CM_Servo;
END_STRUCT
END_TYPE
```

This is a good pattern: keep the HMI structure simple and let the underlying control module interface carry the reusable device behavior.

### Control module layer in the Example Project

The project uses three clear examples of control modules:

- `CM_MotorDol`
- `CM_Door`
- `CM_ServoAX8000`

They are not orchestrated from `MAIN` or `UN_Machine`. They are called only by their owning equipment modules. That is exactly the structure the standard is aiming for.

### Practical guidance from the Example Project

If you are building a new module in this codebase, follow this pattern:

1. Keep `MAIN` short and limited to managers and units.
2. Put machine composition in the unit layer.
3. Put process behavior in equipment modules.
4. Put device behavior in control modules.
5. Use typed structs for module-to-module handshakes.
6. Use PackML state methods plus sequencers for non-trivial process flow.
7. Expose only the necessary HMI interface through dedicated DUTs.

That is the clearest way to stay aligned with both the original Gain standard and the Example Project included in this repository.
