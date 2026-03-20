# Introduction
This standard ensures:
Consistent and readable PLC code
Faster onboarding of engineers
Reduced errors through clear naming
Improved collaboration across teams

## Table Of Contents
- [Introduction](#introduction)
  - [Tabel of contents](#tabel-of-contents)
- [Core Principles](#core-principles)
- [Naming Structure](#naming-structure)
    - [Standard Format](#standard-format)
    - [Examples](#examples)
- [Object Naming (POU’s)](#object-naming-pous)
  - [Type Prefixes](#type-prefixes)
  - [Extensions (OOP)](#extensions-oop)
- [Variable Naming](#variable-naming)
  - [Scope Prefix](#scope-prefix)
  - [Data Type Prefix](#data-type-prefix)
  - [Object Instances](#object-instances)
  - [Standard Components](#standard-components)
  - [Extended Types](#extended-types)
- [External Communication](#external-communication)
- [Standard Abbreviations](#standard-abbreviations)
- [Practical Examples](#practical-examples)
  - [Examples of objects](#examples-of-objects)
  - [Examples of variables](#examples-of-variables)


# Core Principles
Good naming = self-documenting code

✔️Do
- Use PascalCase
- Start with Scope → Type → Functional Name
- Keep names clear and intentional
- Use standard prefixes
- Keep names short but meaningful
- All code and comments must be in English
- Allowed characters: `[A-Z][a-z][0-9]_`
- Structure names from global → specific
- Avoid underscores unless necessary for readability
- Add comments if the name is not self-explanatory

❌ Don’t
- Unclear names as `b1`, `tempVar`, `flag123`
- Negative naming (`bNotRunning`)
- Non-standard abbreviations
- Ambiguous names (`Value`, `Data`)

# Naming Structure

### Standard Format
```
[Scope][Type][FunctionalName]
```
### Examples
```
i_bReqStart
q_bStaRunning
s_fActPosition
```
# Object Naming (POU’s)
## Type Prefixes
| Prefix | Description |
|--------|------------|
| PRG_ | Program |
| FB_ | Function Block |
| F_ | Function |
| CM_ | Control Module |
| EM_ | Equipment Module |
| UN_ | Unit |
| ST_ | Structure / UDT |
| E_ | Enum |
| GVL_ | Global Variables |
| DB_ | Data Block |
| OB_ | Organization Block |
| ITF_ | Interface |

## Extensions (OOP)
| Prefix | Description |
|--------|------------|
| m_ | Public method |
| _m_ | Private method |
| p_ | Public property |
| _p_ | Private/protected property |
| a_ | Public action |
| _a_ | Private action |

Example
```
CM_Motor
CM_Motor.m_Start
CM_Motor.p_fPosition
ST_CM_Motor_Config
```

# Variable Naming
## Scope Prefix
| Prefix | Description |
|--------|------------|
| I_ | Hardware input |
| Q_ | Hardware output |
| i_ | Input parameter |
| q_ | Output parameter |
| iq_ | InOut parameter |
| g_ | Global |
| s_ | Static/local |
| t_ | Temporary |
| c_ | Constant |

## Data Type Prefix
| Prefix | Type |
|--------|------|
| b | Bool |
| n | Integer types |
| f | Float |
| s | String |
| tm | Time |
| dt | Date / DateTime |

## Object Instances
| Prefix | Description |
|--------|------------|
| un | Unit |
| cm | Control Module |
| em | Equipment Module |
| fb | Function Block |
| st | Struct |
| e | Enum |
| itf | Interface reference |

## Standard Components
| Prefix | Component |
|--------|----------|
| ton | On-delay timer |
| tof | Off-delay timer |
| osr | Rising edge trigger |
| osf | Falling edge trigger |
| cu | Counter up |
| cd | Counter down |
| cud | Counter up/down |

## Extended Types
| Prefix | Description |
|--------|------------|
| a | Array of |
| p | Pointer to |
| r | Reference to |
| x | Any |

# External Communication
Include direction in naming:
Direction	Description
ToXXX	Data sent to external system
FromXXX	Data received from external system

Examples
```
g_stPmlTagsToRobot
g_stPmlTagsFromRobot
s_stBtnStop.nToHmi
s_stBtnStop.nFromHmi
```

# Standard Abbreviations
| Prefix | Meaning |
|--------|--------|
| Act | Actual |
| Alm | Alarm |
| Alw | Allow |
| Cfg | Configuration |
| Cmd | Command |
| Err | Error |
| Ilck | Interlock |
| Req | Request |
| Set | Setting |
| Sta | Status |
| Wrn | Warning |

# Practical Examples
✅ Good Practice
```
i_bReqStart        // Request to start
q_bStaRunning      // Running status
s_fActPosition     // Actual position
s_tonStandstill    // Timer
g_acmConveyors     // Global array of control modules
```

❌ Bad Practice
```
bStart        // Missing scope
flag1         // No meaning
tempValue     // Too generic
notRunning    // Negative naming
```

## Examples of objects
| Object Name                         | Type                 | Example Usage                                                      |
|------------------------------------|----------------------|--------------------------------------------------------------------|
| PRG_Main                           | Program              | Main PLC program                                                   |
| GVL_Constants                      | Global variable list | Global area containing common constants                            |
| DB_Constants                       | Data block           | Data block containing common constants                             |
| F_fLimit                           | Function             | Function to limit floating point variables                         |
| FB_SeqTimer                        | Function block       | Function block to measure step times                               |
| EM_Conveyor                        | Equipment module     |                                                                    |
| E_EM_Conveyor_SeqExecute           | Enumerator           | Execute sequence steps for the equipment module conveyor           |
| ST_EM_Conveyor_HMI                 | Struct               | Structure containing the HMI variables for the equipment module    |
| CM_Motor                           | Control module       |                                                                    |
| ST_CM_Motor_Config                 | Struct               | Structure containing the configuration settings for CM_Motor       |
| CM_Motor.m_Start                   | Public method        | Method to start the motor                                          |
| CM_Motor.p_fPosition               | Public property      | Property of motor for the position value                           |

## Examples of variables
| Variable Name       | Scope             | Type               | Example Usage                                  |
|--------------------|------------------|--------------------|-----------------------------------------------|
| I_bBtnStart        | Hardware input    | bool               | Start button                                  |
| I_nValue           | Hardware input    | dword              | Raw value from an analog input card           |
| Q_bLedStartBtn     | Hardware output   | bool               | LED                                           |
| Q_stControlWord    | Hardware output   | struct             | Struct to control an external drive           |
| i_bCmdReset        | Local input       | bool               | Command to reset                              |
| i_pstRecipe        | Local input       | pointer to struct  | Input pointer to recipe struct                |
| q_bStaEnabled      | Local output      | bool               | Enabled status                                |
| s_fActPosition     | Local variable    | real/lreal         | Actual position                               |
| s_tonStandstill    | Local variable    | on-delay timer     | On delay timer for standstill                 |
| t_nIndex           | Temp variable     | int                | Variable for looping in an array              |
| g_acmConveyors     | Global variables  | array of CM        | Global array of control modules               |
