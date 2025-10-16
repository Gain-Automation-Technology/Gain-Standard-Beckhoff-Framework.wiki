# FB_MachineControlsManager (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/1_Management_Layer/MachineControlsManagement/FB_MachineControlsManager.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/1_Management_Layer/MachineControlsManagement/FB_MachineControlsManager.TcPOU)

## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [Outputs](#outputs)
- [Locals](#locals)
- [Methods](#methods)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class FB_MachineControlsManager {
        +i_eCfgCtrlType: E_MachineControlsManager_Type
        +i_astPackML_Status: ARRAY[1..Param_Machine.c_nMaxNrOfUnits] OF ST_PackML_Status
        +i_nCfgNrOfUsedUnits: INT
        +i_stStackLightPackML_Status: ST_PackML_Status
        +i_bStaDownStream_NotRunning: BOOL
        +i_bStaUpStream_NotRunning: BOOL
        +i_bStaLowOnMaterials: BOOL
        +q_stPackML_Command: ST_PackML_Command
        +m_AddHmi() BOOL
        +m_Main()
        +p_bReqStart
        +p_bReqStop
        +p_eActMode
    }

    class FB_BaseExt {
    }

    FB_MachineControlsManager --|> FB_BaseExt : extends

    class ITF_MachineControlsManager {
        <<interface>>
    }

    FB_MachineControlsManager ..|> ITF_MachineControlsManager : implements
```

## Relationships

### Inheritance/Extension

- Extends: [FB_BaseExt](FB_BaseExt-%28POU%29-GBL)
### Interfaces/Implements

- Implements: `ITF_MachineControlsManager`

## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_eCfgCtrlType` |[E_MachineControlsManager_Type](E_MachineControlsManager_Type-%28DUT%29-GBL)| `` | Mode manage type, selection by enum E_ModeManager_Type |
| `i_astPackML_Status` |`ARRAY[1..Param_Machine.c_nMaxNrOfUnits] OF ST_PackML_Status`| `` |  |
| `i_nCfgNrOfUsedUnits` |`INT`| `` |  |
| `i_stStackLightPackML_Status` |[ST_PackML_Status](ST_PackML_Status-%28DUT%29-GBL)| `` | PackML status to control the stack-light |
| `i_bStaDownStream_NotRunning` |`BOOL`| `` | Status needed to control the stack-light |
| `i_bStaUpStream_NotRunning` |`BOOL`| `` | Status needed to control the stack-light |
| `i_bStaLowOnMaterials` |`BOOL`| `` | Status needed to control the stack-light |

## Outputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `q_stPackML_Command` |[ST_PackML_Command](ST_PackML_Command-%28DUT%29-GBL)| `` |  |

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_itfConfig` |`ITF_MachineControlsManager_Config`| `` | Configuration struct as an interface |
| `s_fbConfig` |`FB_MachineControlsManager_Config`| `` |  |
| `s_itfStatistics` |`ITF_BaseExt_Statistics`| `` | Statistics |
| `s_fbStatistics` |`FB_BaseExt_Statistics`| `` |  |
| `s_bReqStartFromItf` |`BOOL`| `` | From HMI via interface |
| `s_bReqStopFromItf` |`BOOL`| `` |  |
| `s_eReqModeFromItf` |[E_PackML_Mode](E_PackML_Mode-%28DUT%29-GBL)| `E_PackML_Mode.Production` | Request mode |
| `s_itfHmi` |`ITF_Hmi_Base`| `` | Hmi connection |
| `s_afbDiBtnStart` |`ARRAY[1..Param_Machine.c_nMachineControlsManager_NrOfStartButtons] OF FB_DigitalInput`| `` | Buttons |
| `s_afbDiBtnStop` |`ARRAY[1..Param_Machine.c_nMachineControlsManager_NrOfStopButtons] OF FB_DigitalInput`| `` |  |
| `s_fbDoStartButtonLight` |`FB_DigitalOutput`| `` | Light in the start button |
| `s_fbDoStopButtonLight` |`FB_DigitalOutput`| `` | Light in the stop button |
| `s_fbStackLight` |`FB_StackLights`| `` | Stack light |
| `s_bReqStart` |`BOOL`| `` |  |
| `s_bReqStop` |`BOOL`| `` |  |
| `s_nIndex` |`INT`| `` |  |
| `s_osrReqStart` |`R_TRIG`| `` |  |
| `s_osrReqStop` |`R_TRIG`| `` |  |
| `s_eReqModeFromHmiPrev` |[E_PackML_Mode](E_PackML_Mode-%28DUT%29-GBL)| `` | Request mode |
| `s_nCfgNrOfUsedUnits` |`INT`| `` |  |


## Methods

<details>
<summary><strong>_m_ControlByStartStop</strong> → BOOL</summary>

Control by start stop

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bReqStart` | `BOOL` | INPUT |  |
| `i_bReqStop` | `BOOL` | INPUT |  |

#### Returns
**BOOL**

</details>

<details>
<summary><strong>_m_ControlByStartStopMode</strong> → BOOL</summary>

Control by start stop mode

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bReqStart` | `BOOL` | INPUT |  |
| `i_bReqStop` | `BOOL` | INPUT |  |
| `i_eReqMode` | `E_PackML_Mode` | INPUT |  |

#### Returns
**BOOL**

</details>

<details>
<summary><strong>_m_ControlUserDefined</strong> → BOOL</summary>

Control user defined

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bReqStart` | `BOOL` | INPUT |  |
| `i_bReqStop` | `BOOL` | INPUT |  |
| `i_eReqMode` | `E_PackML_Mode` | INPUT |  |

#### Returns
**BOOL**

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
<summary><strong>_m_Logic_ButtonLights</strong></summary>

Set button-lights outputs. s_fbDoStartButtonLight is active when actual PackML state is idle. s_fbDoStopButtonLight is always off.
Overwrite this method te create another logic for s_fbDoStartButtonLight and s_fbDoStopButtonLight

</details>

<details>
<summary><strong>_m_Logic_StackLight</strong></summary>

Method to control the machine/line main stack light according to PackML.
Stack lights are turned on and off according to PackML
Overwrite this method te create another logic for s_fbDoStartButtonLight and s_fbDoStopButtonLight

</details>

<details>
<summary><strong>m_AddHmi</strong> → BOOL</summary>

Method to add HMI

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_itfHmi` | `ITF_Hmi_Base` | INPUT |  |

#### Returns
**BOOL**

</details>

<details>
<summary><strong>m_Main</strong></summary>

Main method of the Manager.

</details>

## Properties

<details>
<summary><strong>p_bReqStart</strong></summary>

```st
PROPERTY p_bReqStart : = &#39;call&#39;}
```

</details>

<details>
<summary><strong>p_bReqStop</strong></summary>

```st
PROPERTY p_bReqStop : = &#39;call&#39;}
```

</details>

<details>
<summary><strong>p_eActMode</strong></summary>

```st
PROPERTY p_eActMode : = &#39;call&#39;}
```

</details>

<details>
<summary><strong>p_eActState</strong></summary>

```st
PROPERTY p_eActState : = &#39;call&#39;}
```

</details>

<details>
<summary><strong>p_eReqMode</strong></summary>

```st
PROPERTY p_eReqMode : = &#39;call&#39;}
```

</details>

<details>
<summary><strong>p_itfConfig</strong></summary>

```st
PROPERTY p_itfConfig
```

</details>

