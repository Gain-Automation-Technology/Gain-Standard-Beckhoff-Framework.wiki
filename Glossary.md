# Glossary

[Home](Home)

This glossary defines the terminology used throughout the GSBF library documentation.

---

## TwinCAT Core Concepts

### POU (Program Organization Unit)
A **Program Organization Unit** is the fundamental building block in TwinCAT programming. POUs can be one of three types:

- **FUNCTION_BLOCK (FB)**: Stateful code blocks that maintain data between calls. Named with `FB_` prefix.
- **FUNCTION (FUN)**: Stateless code blocks that return a single value. Named with `F_` prefix or no prefix.
- **PROGRAM (PRG)**: Top-level execution units that run cyclically. Named with `PRG_` prefix or `MAIN`.

💡 **In this documentation**: We use "POU" as the general term and specify the type (Function Block, Function, Program) when relevant.

### DUT (Data Unit Type)
A **Data Unit Type** defines custom data structures in TwinCAT. DUTs can be:

- **ENUM**: Enumeration types defining a set of named constants. Named with `E_` prefix.
- **STRUCT**: Structure types grouping multiple variables. Named with `ST_` prefix.
- **UNION**: Union types allowing different data interpretations. Named with `U_` prefix.
- **ALIAS**: Type aliases for existing types. Named with `T_` prefix.

💡 **In this documentation**: Individual data types are referred to by their specific type (Enum, Struct, Union, Alias).

### GVL (Global Variable List)
A **Global Variable List** defines variables accessible throughout the entire project. Common naming patterns:

- `GVL_*`: General global variables
- `Param_*`: Parameter lists for configuration
- `Const_*`: Global constants

### Interface (ITF)
An **Interface** defines a contract that Function Blocks can implement, ensuring consistent behavior across different implementations. Named with `ITF_` prefix.

💡 **In this documentation**: Interfaces have their own dedicated pages showing methods, properties, and implementing classes.

---

## GSBF-Specific Terminology

### Control Module (CM)
A **Control Module** is a specialized Function Block that encapsulates hardware control logic. Common types:

- `CM_Servo_*`: Servo motor control modules
- `CM_Motor*`: Motor control modules (DOL, VFD)
- `CM_Valve`: Valve control module
- `CM_Encoder`: Encoder feedback module

Control Modules typically:
- Extend from `FB_CM_Base`
- Include state machines for lifecycle management
- Provide hardware abstraction

### Equipment Module (EM)
An **Equipment Module** represents a complete machine subsystem composed of multiple Control Modules. Equipment Modules:

- Coordinate multiple Control Modules
- Implement PackML state management
- Handle subsystem-level sequencing

### Management Layer
The **Management Layer** provides system-wide services:

- **Alarm Management**: `FB_AlarmHandler`, `FB_AlarmManager`, `FB_AlarmCollector`
- **License Management**: `FB_LicenseManager` (GSBF_License)
- **Machine Controls**: Start/Stop/Reset functionality
- **PackML Management**: ISA-88 state management

---

## Naming Conventions

### Prefixes

| Prefix | Meaning | Example |
|--------|---------|---------|
| `FB_` | Function Block | `FB_AlarmHandler` |
| `F_` | Function | `F_MatrixMultiply` |
| `PRG_` | Program | `PRG_Main` |
| `E_` | Enumeration | `E_Alarm_Severity` |
| `ST_` | Structure | `ST_AlarmCollector_Config` |
| `U_` | Union | `U_DataBuffer` |
| `T_` | Type Alias | `T_AmsNetID` |
| `GVL_` | Global Variable List | `GVL_Constants` |
| `ITF_` | Interface | `ITF_AlarmCollector` |
| `CM_` | Control Module | `CM_Servo_Base` |
| `EM_` | Equipment Module | `EM_ConveyorSystem` |

### Variable Prefixes

| Prefix | Scope | Example |
|--------|-------|---------|
| `i_` | Input parameter | `i_bEnable` |
| `o_` | Output parameter | `o_bDone` |
| `io_` | In/Out parameter | `io_stData` |
| `p_` | Property | `p_stConfig` |
| `m_` | Method | `m_Reset` |
| `st` | Local variable (struct) | `stConfig` |
| `b` | Boolean | `bEnabled` |
| `n` | Numeric | `nCounter` |
| `r` | Real | `rVelocity` |
| `s` | String | `sMessage` |

### State/Command Indicators

| Indicator | Meaning | Example |
|-----------|---------|---------|
| `Cmd` | Command | `bCmdReset` |
| `Sta` | Status/State | `nStaCounter` |
| `Cfg`/`Config` | Configuration | `stConfig` |
| `Seq` | Sequence | `eSeqMain` |

---

## Common Abbreviations

| Abbreviation | Full Term |
|--------------|-----------|
| **AF** | Analog Feedback |
| **AI** | Analog Input |
| **AO** | Analog Output |
| **AMS** | Automation Message Specification |
| **CA** | Collision Avoidance (XTS) |
| **DI** | Digital Input |
| **DO** | Digital Output |
| **DOL** | Direct-On-Line (motor starter) |
| **FB** | Function Block |
| **GVL** | Global Variable List |
| **HMI** | Human-Machine Interface |
| **NC** | Numerical Control |
| **PID** | Proportional-Integral-Derivative |
| **PLC** | Programmable Logic Controller |
| **POU** | Program Organization Unit |
| **VFD** | Variable Frequency Drive |
| **XTS** | eXtended Transport System |

---

## Related Documentation

- [Gain standard v2.4 - PLC naming conventions](Gain-standard-v2.4---PLC-naming-conventions)
- [Gain standard v0.2 - PLC coding guidelines](Gain-standard-v0.2---PLC-coding-guidelines)
- [All POUs](All-POUs)
- [All Data Types](All-Data-Types)
- [All Interfaces](All-Interfaces)

---

<!-- generated: 09-12-2025 13:38 UTC +02:00 -->