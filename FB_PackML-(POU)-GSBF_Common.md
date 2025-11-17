
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/PackML/FB_PackML.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/PackML/FB_PackML.TcPOU)

# FB_PackML (FUNCTION_BLOCK)

## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Inputs](#inputs)- [Outputs](#outputs)- [Locals](#locals)- [Methods](#methods)
## Class Diagram

```mermaid
classDiagram
    class FB_PackML {
        +m_AddChild()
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
        +m_SetChildCommand()
        +m_UpdateStatus()
        +p_bAlwStateChange
        +p_bCfgEnable
        +p_bStaEnabled
        +p_bStateComplete
        +p_bStateEntry
        +p_bSubStateEntry
        +p_eActCntrlCmd
        +p_eActMode
        +p_eActReqMode
        +p_eActReqState
        +p_eActState
        +p_eReqMode
        +p_itfStatusManager
        +p_nActReqSubState
        +p_nActSubState
        +p_tmStateTime
        +p_sInstancePath : FB_Base
        +i_itfPackML_Parent : ITF_PackML_Parent
        +i_stPackML_Command : ST_PackML_Command
        +q_stStatus : ST_PackML_Status
        +s_eParentReqMode : E_PackML_Mode
        +s_stParentCntrlBits : ST_PackML_CntrlCmdBits
        +s_eExtReqMode : E_PackML_Mode
        +s_eExtCntrlCmd : E_PackML_CntrlCmd
        +s_stExtCntrlBits : ST_PackML_CntrlCmdBits
        +s_stConfig : ST_PackML_Config
        +s_stStatus : ST_PackML_Status
        +s_astPackML_ChildrenList : ARRAY[1..Param_PackML.c_nMaxNrOfChildrenPerParent] OF ST_PackML_Child
        +s_bStaEnabled : BOOL
        +s_bCfgParentless : BOOL
        +s_nCfgNrOfChildren : INT
        +s_fbStateCtrl : FB_SeqControl
        +s_fbSubStateCtrl : FB_SeqControl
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


## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
|------|------|----------|---------------|-------------|
| [i_itfPackML_Parent](ITF_PackML_Parent-%28ITF%29-GSBF_Common) | Input | ITF_PackML_Parent | FB_PackML | Interface to the parent Omac PackML |
| [i_stPackML_Command](ST_PackML_Command-%28DUT%29-GSBF_Common) | Input | ST_PackML_Command | FB_PackML | Commands from a manager (Unit only) |
| m_AddChild | Method | BOOL | FB_PackML | Add child |
| m_Main | Method |  | FB_PackML | PackML control and handling. Handles - External commands - mode requests,  - state control,  - alarm actions to PackML commands - and PackML commands of the child EMs |
| m_ReqAbort | Method |  | FB_PackML | Method to request abort state. Returns TRUE if actual state is Aborting or Aborted. |
| m_ReqClear | Method |  | FB_PackML | Method to request clear state. Returns TRUE if actual state is NOT Aborting and NOT Aborted. |
| m_ReqComplete | Method |  | FB_PackML | Method to request complete state. Returns TRUE if actual state is Completing or Completed. |
| m_ReqHold | Method |  | FB_PackML | Method to request hold state. Returns TRUE if actual state is Holding or Held. |
| m_ReqMode | Method |  | FB_PackML | Method to request a PackML mode. Returns TRUE if actual mode is equal to requested mode. |
| m_ReqReset | Method |  | FB_PackML | Method to request reset state. Returns TRUE if actual state is Resetting or IDLE. |
| m_ReqStart | Method |  | FB_PackML | Method to request execute state. Returns TRUE if actual state is Starting or Execute. |
| m_ReqStop | Method |  | FB_PackML | Method to request stop state from the modules logic. Returns TRUE if actual state is Stopping or Stopped. |
| m_ReqSuspend | Method |  | FB_PackML | Method to request suspend state. Returns TRUE if actual state is Suspending or Suspended. |
| m_ReqUnhold | Method |  | FB_PackML | Method to request unhold state. Returns TRUE if actual state is NOT Holding and NOT Held. |
| m_ReqUnsuspend | Method |  | FB_PackML | Method to request unsuspend state. Returns TRUE if actual state is NOT Suspending and NOT Suspended. |
| m_SetChildCommand | Method | BOOL | FB_PackML | Set child command |
| m_UpdateStatus | Method |  | FB_PackML | PackML status for an EM or unit.  Gets the PackML status of the child EMs |
| [q_stStatus](ST_PackML_Status-%28DUT%29-GSBF_Common) | Output | ST_PackML_Status | FB_PackML |  |
| p_bAlwStateChange | Property | BOOL | FB_PackML |  |
| p_bCfgEnable | Property | BOOL | FB_PackML |  |
| p_bStaEnabled | Property | BOOL | FB_PackML |  |
| p_bStateComplete | Property | BOOL | FB_PackML |  |
| p_bStateEntry | Property | BOOL | FB_PackML |  |
| p_bSubStateEntry | Property | BOOL | FB_PackML |  |
| [p_eActCntrlCmd](E_PackML_CntrlCmd-%28DUT%29-GSBF_Common) | Property | E_PackML_CntrlCmd | FB_PackML |  |
| [p_eActMode](E_PackML_Mode-%28DUT%29-GSBF_Common) | Property | E_PackML_Mode | FB_PackML |  |
| [p_eActReqMode](E_PackML_Mode-%28DUT%29-GSBF_Common) | Property | E_PackML_Mode | FB_PackML |  |
| [p_eActReqState](E_PackML_State-%28DUT%29-GSBF_Common) | Property | E_PackML_State | FB_PackML |  |
| [p_eActState](E_PackML_State-%28DUT%29-GSBF_Common) | Property | E_PackML_State | FB_PackML |  |
| [p_eReqMode](E_PackML_Mode-%28DUT%29-GSBF_Common) | Property | E_PackML_Mode | FB_PackML |  |
| [p_itfStatusManager](ITF_PackML_StatusManager-%28ITF%29-GSBF_Common) | Property | ITF_PackML_StatusManager | FB_PackML |  |
| p_nActReqSubState | Property | INT | FB_PackML |  |
| p_nActSubState | Property | INT | FB_PackML |  |
| p_sInstancePath | Property | T_MaxString | [FB_Base](FB_Base-%28POU%29-GSBF_Common) |  |
| p_tmStateTime | Property | TIME | FB_PackML |  |

## Relationships

### Inheritance/Extension

- Extends: [FB_Base](FB_Base-%28POU%29-GSBF_Common)
## Inputs

| Name | Type | Description |
| ---- | ---- | ----------- |
| `i_itfPackML_Parent` | [ITF_PackML_Parent](ITF_PackML_Parent-%28ITF%29-GSBF_Common) | Interface to the parent Omac PackML |
| `i_stPackML_Command` | [ST_PackML_Command](ST_PackML_Command-%28DUT%29-GSBF_Common) | Commands from a manager (Unit only) |

## Outputs

| Name | Type | Description |
| ---- | ---- | ----------- |
| `q_stStatus` | [ST_PackML_Status](ST_PackML_Status-%28DUT%29-GSBF_Common) |  |


## Locals

| Name | Type | Description |
| ---- | ---- | ----------- |
| `s_eParentReqMode` | [E_PackML_Mode](E_PackML_Mode-%28DUT%29-GSBF_Common) | Use the variables in _m_SetActCntrlCmd for debugging purposes |
| `s_stParentCntrlBits` | [ST_PackML_CntrlCmdBits](ST_PackML_CntrlCmdBits-%28DUT%29-GSBF_Common) |  |
| `s_eExtReqMode` | [E_PackML_Mode](E_PackML_Mode-%28DUT%29-GSBF_Common) |  |
| `s_eExtCntrlCmd` | [E_PackML_CntrlCmd](E_PackML_CntrlCmd-%28DUT%29-GSBF_Common) |  |
| `s_stExtCntrlBits` | [ST_PackML_CntrlCmdBits](ST_PackML_CntrlCmdBits-%28DUT%29-GSBF_Common) |  |
| `s_stConfig` | [ST_PackML_Config](ST_PackML_Config-%28DUT%29-GSBF_Common) | PackML control |
| `s_stStatus` | [ST_PackML_Status](ST_PackML_Status-%28DUT%29-GSBF_Common) |  |
| `s_astPackML_ChildrenList` | [ARRAY[1..Param_PackML.c_nMaxNrOfChildrenPerParent] OF ST_PackML_Child](ST_PackML_Child-%28DUT%29-GSBF_Common) |  |
| `s_bStaEnabled` | `BOOL` |  |
| `s_bCfgParentless` | `BOOL` |  |
| `s_nCfgNrOfChildren` | `INT` |  |
| `s_fbStateCtrl` | [FB_SeqControl](FB_SeqControl-%28POU%29-GSBF_Common) |  |
| `s_fbSubStateCtrl` | [FB_SeqControl](FB_SeqControl-%28POU%29-GSBF_Common) |  |


## Properties

| Name | Type | DataType | Description |
| ---- | ---- | ---------- | ----------- |
| `p_bAlwStateChange` | `BOOL` | FB_PackML |  |
| `p_bCfgEnable` | `BOOL` | FB_PackML |  |
| `p_bStaEnabled` | `BOOL` | FB_PackML |  |
| `p_bStateComplete` | `BOOL` | FB_PackML |  |
| `p_bStateEntry` | `BOOL` | FB_PackML |  |
| `p_bSubStateEntry` | `BOOL` | FB_PackML |  |
| `p_eActCntrlCmd` | `E_PackML_CntrlCmd` | FB_PackML |  |
| `p_eActMode` | `E_PackML_Mode` | FB_PackML |  |
| `p_eActReqMode` | `E_PackML_Mode` | FB_PackML |  |
| `p_eActReqState` | `E_PackML_State` | FB_PackML |  |
| `p_eActState` | `E_PackML_State` | FB_PackML |  |
| `p_eReqMode` | `E_PackML_Mode` | FB_PackML |  |
| `p_itfStatusManager` | `ITF_PackML_StatusManager` | FB_PackML |  |
| `p_nActReqSubState` | `INT` | FB_PackML |  |
| `p_nActSubState` | `INT` | FB_PackML |  |
| `p_tmStateTime` | `TIME` | FB_PackML |  |
| `p_sInstancePath` | `T_MaxString` | FB_Base |  |

## Methods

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
