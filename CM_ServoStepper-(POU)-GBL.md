# CM_ServoStepper (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Motion/CM_ServoStepper/CM_ServoStepper.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Motion/CM_ServoStepper/CM_ServoStepper.TcPOU)

## Contents

- [Class Diagram](#class-diagram)
- [Locals](#locals)
- [Methods](#methods)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class CM_ServoStepper {
        +m_Home()
        +m_Main()
        +m_AddHmi(): BOOL
        +p_itfAlarms
        +p_itfConfig
        +p_itfHardware
    }

    class CM_Servo_Base {
    }

    CM_ServoStepper --|> CM_Servo_Base : extends

    class ITF_CM_ServoStepper {
        <<interface>>
    }

    CM_ServoStepper ..|> ITF_CM_ServoStepper : implements
```

## Relationships

### Inheritance/Extension

- Extends: [CM_Servo_Base](CM_Servo_Base-%28POU%29-GBL)
### Interfaces/Implements

- Implements: `ITF_CM_ServoStepper`

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_itfConfig` |`ITF_CM_ServoStepper_Config`| `s_fbConfig` | Configuration struct as an interface |
| `s_fbConfig` |`FB_CM_ServoStepper_Config`| `` |  |
| `s_itfStatistics` |`ITF_CM_Base_Statistics`| `s_fbStatistics` | Statistics |
| `s_fbStatistics` |`FB_CM_Base_Statistics`| `` |  |
| `s_itfAlarms` |`ITF_CM_ServoStepper_Alarms`| `s_fbAlarms` |  |
| `s_fbAlarms` |`FB_CM_ServoStepper_Alarms`| `` |  |
| `s_fbHardware` |`FB_CM_ServoStepper_Hardware`| `` |  |


## Methods

<details>
<summary><strong>_m_Alarms</strong></summary>

Monitor alarm conditions.

</details>

<details>
<summary><strong>_m_Init</strong></summary>

Module initialization, set initial data.

</details>

<details>
<summary><strong>_m_InitInterfaces</strong> → BOOL;</summary>

Module initialization, set config interface.

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_itfConfig` | `ITF_BaseExt_Config` | INPUT |  |
| `i_itfStatistics` | `ITF_BaseExt_Statistics` | INPUT |  |

#### Returns
**BOOL;**

</details>

<details>
<summary><strong>_m_Inputs</strong></summary>

Read hardware and module inputs. If applicable, apply filtering, scaling and/or conversion to local variables.

</details>

<details>
<summary><strong>m_Home</strong></summary>

Move/Home to the reference position. 
Uses the Beckhoff library function MC_Home.
Do a reference run by using the Beckhoff library function MC_Home.

Returns TRUE if servo is referenced AND ready to move.

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdExecute` | `BOOL` | INPUT |  |
| `i_bForceReference` | `BOOL` | INPUT |  |
| `i_eHomingMode` | `MC_HomingMode` | INPUT |  |
| `i_eBufferMode` | `MC_BufferMode` | INPUT |  |
| `i_fPosition` | `LREAL` | INPUT |  |
| `i_stOptions` | `ST_HomingOptions` | INPUT |  |

</details>

<details>
<summary><strong>m_Main</strong></summary>

Main method of the Control Module

</details>

## Properties

<details>
<summary><strong>p_itfAlarms</strong></summary>

```st
PROPERTY p_itfAlarms
```

</details>

<details>
<summary><strong>p_itfConfig</strong></summary>

```st
PROPERTY p_itfConfig
```

</details>

<details>
<summary><strong>p_itfHardware</strong></summary>

```st
PROPERTY p_itfHardware
```

</details>

<details>
<summary><strong>p_itfStaReferenceSensor</strong></summary>

```st
PROPERTY p_itfStaReferenceSensor
```

</details>

<details>
<summary><strong>p_itfStatistics</strong></summary>

```st
PROPERTY p_itfStatistics
```

</details>

<details>
<summary><strong>p_nStaDriveErrorCode</strong></summary>

```st
PROPERTY p_nStaDriveErrorCode
```

</details>

