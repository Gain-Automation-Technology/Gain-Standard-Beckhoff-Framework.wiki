# FB_PackML (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/PackML/FB_PackML.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/PackML/FB_PackML.TcPOU)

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
    class FB_PackML {
        +i_itfPackML_Parent: ITF_PackML_Parent
        +i_stAlarmStates: ST_AlarmCollector_ActionStates
        +i_stPackML_Command: ST_PackML_Command
        +q_stStatus: ST_PackML_Status
        +m_AddChild() BOOL
        +m_Main()
        +m_ReqAbort()
        +m_ReqClear()
        +m_ReqComplete()
        +m_ReqHold()
        +m_ReqMode()
        +m_ReqReset()
        +m_ReqStart()
        +m_ReqStop()
        +m_ReqSuspend()
        +m_ReqUnhold()
        +m_ReqUnsuspend()
        +m_SetChildCommand() BOOL
        +m_UpdateStatus()
        +m_AddHmi(): BOOL
        +p_bAlwStateChange
        +p_bCfgEnable
        +p_bStaEnabled
    }

    class FB_Base {
    }

    FB_PackML --|> FB_Base : extends

    class ITF_PackML_Parent {
        <<interface>>
    }

    FB_PackML ..|> ITF_PackML_Parent : implements

    class ITF_PackML_Data {
        <<interface>>
    }

    FB_PackML ..|> ITF_PackML_Data : implements

    class ITF_PackML_Command {
        <<interface>>
    }

    FB_PackML ..|> ITF_PackML_Command : implements

    class ITF_PackML_Child {
        <<interface>>
    }

    FB_PackML ..|> ITF_PackML_Child : implements
```

## Relationships

### Inheritance/Extension

- Extends: [FB_Base](FB_Base-%28POU%29-GBL)
### Interfaces/Implements

- Implements: `ITF_PackML_Parent`, `ITF_PackML_Data`, `ITF_PackML_Command`, `ITF_PackML_Child`

## Related Components

This POU uses the following components:- `E_PackML_CntrlCmd`- `E_PackML_Mode`- `FB_SeqControl`- `ITF_PackML_Parent`- `ST_AlarmCollector_ActionStates`- `ST_PackML_CntrlCmdBits`- `ST_PackML_Command`- `ST_PackML_Config`- `ST_PackML_Status`

## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_itfPackML_Parent` |`ITF_PackML_Parent`| `` | Interface to the parent Omac PackML |
| `i_stAlarmStates` |[ST_AlarmCollector_ActionStates](ST_AlarmCollector_ActionStates-%28DUT%29-GBL)| `` | Actual collected ActionStates from the AlarmCollector |
| `i_stPackML_Command` |[ST_PackML_Command](ST_PackML_Command-%28DUT%29-GBL)| `` | Commands from a manager (Unit only) |

## Outputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `q_stStatus` |[ST_PackML_Status](ST_PackML_Status-%28DUT%29-GBL)| `` |  |

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_eParentReqMode` |[E_PackML_Mode](E_PackML_Mode-%28DUT%29-GBL)| `` | Use the variables in _m_SetActCntrlCmd for debugging purposes |
| `s_stParentCntrlBits` |[ST_PackML_CntrlCmdBits](ST_PackML_CntrlCmdBits-%28DUT%29-GBL)| `` |  |
| `s_eExtReqMode` |[E_PackML_Mode](E_PackML_Mode-%28DUT%29-GBL)| `` |  |
| `s_eExtCntrlCmd` |[E_PackML_CntrlCmd](E_PackML_CntrlCmd-%28DUT%29-GBL)| `` |  |
| `s_stExtCntrlBits` |[ST_PackML_CntrlCmdBits](ST_PackML_CntrlCmdBits-%28DUT%29-GBL)| `` |  |
| `s_stConfig` |[ST_PackML_Config](ST_PackML_Config-%28DUT%29-GBL)| `` | s_itfStatusManager				: ITF_PackML_StatusManager; |
| `s_stStatus` |[ST_PackML_Status](ST_PackML_Status-%28DUT%29-GBL)| `` |  |
| `s_astPackML_ChildrenList` |`ARRAY[1..Param_PackML.c_nMaxNrOfChildrenPerParent] OF ST_PackML_Child`| `` |  |
| `s_bStaEnabled` |`BOOL`| `` |  |
| `s_bCfgParentless` |`BOOL`| `` |  |
| `s_nCfgNrOfChildren` |`INT`| `` |  |
| `s_fbStateCtrl` |`FB_SeqControl`| `` |  |
| `s_fbSubStateCtrl` |`FB_SeqControl`| `` |  |


## Methods

<details>
<summary><strong>_m_CheckChildAtFurtherState</strong> → BOOL</summary>

Check child at further state

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_eActChildState` | `E_PackML_State` | INPUT |  |
| `i_eActState` | `E_PackML_State` | INPUT |  |

#### Returns
**BOOL**

</details>

<details>
<summary><strong>_m_CheckChildAtNextState</strong> → BOOL</summary>

Check child at next state

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_eActChildState` | `E_PackML_State` | INPUT |  |
| `i_eActState` | `E_PackML_State` | INPUT |  |

#### Returns
**BOOL**

</details>

<details>
<summary><strong>_m_GetChildrenStatus</strong></summary>

Get children status

</details>

<details>
<summary><strong>_m_Init</strong></summary>

Module initialization, set initial data.

</details>

<details>
<summary><strong>_m_ModeControl</strong></summary>

Mode control

</details>

<details>
<summary><strong>_m_SetActCntrlCmd</strong></summary>

Set act cntrl cmd

</details>

<details>
<summary><strong>_m_SetChildrenCommands</strong></summary>

Set children commands

</details>

<details>
<summary><strong>_m_SetReqMode</strong></summary>

Set req mode

</details>

<details>
<summary><strong>_m_StateModel</strong></summary>

State model

</details>

<details>
<summary><strong>_m_SubStates</strong> → BOOL</summary>

Sub states

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_eActualState` | `E_PackML_State` | INPUT |  |

#### Returns
**BOOL**

</details>

<details>
<summary><strong>m_AddChild</strong> → BOOL</summary>

Add child

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_itfChild` | `ITF_PackML_Child` | INPUT |  |

#### Returns
**BOOL**

</details>

<details>
<summary><strong>m_Main</strong></summary>

PackML control and handling.
Handles
- External commands
- mode requests, 
- state control, 
- alarm actions to PackML commands
- and PackML commands of the child EMs

</details>

<details>
<summary><strong>m_ReqAbort</strong></summary>

Method to request abort state.
Returns TRUE if actual state is Aborting or Aborted.

</details>

<details>
<summary><strong>m_ReqClear</strong></summary>

Method to request clear state.
Returns TRUE if actual state is NOT Aborting and NOT Aborted.

</details>

<details>
<summary><strong>m_ReqComplete</strong></summary>

Method to request complete state.
Returns TRUE if actual state is Completing or Completed.

</details>

<details>
<summary><strong>m_ReqHold</strong></summary>

Method to request hold state.
Returns TRUE if actual state is Holding or Held.

</details>

<details>
<summary><strong>m_ReqMode</strong></summary>

Method to request a PackML mode.
Returns TRUE if actual mode is equal to requested mode.

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_eReqMode` | `E_PackML_Mode` | INPUT |  |

</details>

<details>
<summary><strong>m_ReqReset</strong></summary>

Method to request reset state.
Returns TRUE if actual state is Resetting or IDLE.

</details>

<details>
<summary><strong>m_ReqStart</strong></summary>

Method to request execute state.
Returns TRUE if actual state is Starting or Execute.

</details>

<details>
<summary><strong>m_ReqStop</strong></summary>

Method to request stop state from the modules logic.
Returns TRUE if actual state is Stopping or Stopped.

</details>

<details>
<summary><strong>m_ReqSuspend</strong></summary>

Method to request suspend state.
Returns TRUE if actual state is Suspending or Suspended.

</details>

<details>
<summary><strong>m_ReqUnhold</strong></summary>

Method to request unhold state.
Returns TRUE if actual state is NOT Holding and NOT Held.

</details>

<details>
<summary><strong>m_ReqUnsuspend</strong></summary>

Method to request unsuspend state.
Returns TRUE if actual state is NOT Suspending and NOT Suspended.

</details>

<details>
<summary><strong>m_SetChildCommand</strong> → BOOL</summary>

Set child command

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_eReqMode` | `E_PackML_Mode` | INPUT |  |
| `i_stCntrlCmdBits` | `ST_PackML_CntrlCmdBits` | INPUT |  |
| `i_bAlwStateChange` | `BOOL` | INPUT |  |

#### Returns
**BOOL**

</details>

<details>
<summary><strong>m_UpdateStatus</strong></summary>

PackML status for an EM or unit. 
Gets the PackML status of the child EMs

</details>

## Properties

<details>
<summary><strong>p_bAlwStateChange</strong></summary>

```st
PROPERTY p_bAlwStateChange : = &#39;call&#39;}
```

</details>

<details>
<summary><strong>p_bCfgEnable</strong></summary>

```st
PROPERTY p_bCfgEnable : = &#39;call&#39;}
```

</details>

<details>
<summary><strong>p_bStaEnabled</strong></summary>

```st
PROPERTY p_bStaEnabled : = &#39;call&#39;}
```

</details>

<details>
<summary><strong>p_bStateComplete</strong></summary>

```st
PROPERTY p_bStateComplete : = &#39;call&#39;}
```

</details>

<details>
<summary><strong>p_bStateEntry</strong></summary>

```st
PROPERTY p_bStateEntry : = &#39;call&#39;}
```

</details>

<details>
<summary><strong>p_bSubStateEntry</strong></summary>

```st
PROPERTY p_bSubStateEntry : = &#39;call&#39;}
```

</details>

<details>
<summary><strong>p_eActCntrlCmd</strong></summary>

```st
PROPERTY p_eActCntrlCmd : = &#39;call&#39;}
```

</details>

<details>
<summary><strong>p_eActMode</strong></summary>

```st
PROPERTY p_eActMode : = &#39;call&#39;}
```

</details>

<details>
<summary><strong>p_eActReqMode</strong></summary>

```st
PROPERTY p_eActReqMode : = &#39;call&#39;}
```

</details>

<details>
<summary><strong>p_eActReqState</strong></summary>

```st
PROPERTY p_eActReqState : = &#39;call&#39;}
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
<summary><strong>p_itfStatusManager</strong></summary>

```st
PROPERTY p_itfStatusManager : ITF_PackML_StatusManager
```

</details>

<details>
<summary><strong>p_nActReqSubState</strong></summary>

```st
PROPERTY p_nActReqSubState : = &#39;call&#39;}
```

</details>

<details>
<summary><strong>p_nActSubState</strong></summary>

```st
PROPERTY p_nActSubState : = &#39;call&#39;}
```

</details>

<details>
<summary><strong>p_tmStateTime</strong></summary>

```st
PROPERTY p_tmStateTime : = &#39;call&#39;}
```

</details>

