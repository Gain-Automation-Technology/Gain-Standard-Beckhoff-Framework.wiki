

<div style="display: flex; gap: 12px; margin-bottom: 18px; flex-wrap: wrap;">
	<a href="GBL-library" style="background: #667eea; color: white; padding: 8px 18px; border-radius: 6px; text-decoration: none; font-weight: bold;">⬅️ Back to GBL Library</a>
	<a href="POUs-GBL.md" style="background: #764ba2; color: white; padding: 8px 18px; border-radius: 6px; text-decoration: none; font-weight: bold;">POUs (GBL)</a>
</div>

# FB_PackML (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/PackML/FB_PackML.TcPOU](GBL/POUs/5_Auxiliary/PackML/FB_PackML.TcPOU)
## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Inputs](#inputs)- [Outputs](#outputs)- [Methods](#methods)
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

| Inherited from | Name | Type | Description |
|---------------|------|------|-------------|
| FB_PackML | m_AddChild | Method | Add child |
| FB_PackML | m_Main | Method | PackML control and handling. Handles - External commands - mode requests,  - state control,  - alarm actions to PackML commands - and PackML commands of the child EMs |
| FB_PackML | m_ReqAbort | Method | Method to request abort state. Returns TRUE if actual state is Aborting or Aborted. |
| FB_PackML | m_ReqClear | Method | Method to request clear state. Returns TRUE if actual state is NOT Aborting and NOT Aborted. |
| FB_PackML | m_ReqComplete | Method | Method to request complete state. Returns TRUE if actual state is Completing or Completed. |
| FB_PackML | m_ReqHold | Method | Method to request hold state. Returns TRUE if actual state is Holding or Held. |
| FB_PackML | m_ReqMode | Method | Method to request a PackML mode. Returns TRUE if actual mode is equal to requested mode. |
| FB_PackML | m_ReqReset | Method | Method to request reset state. Returns TRUE if actual state is Resetting or IDLE. |
| FB_PackML | m_ReqStart | Method | Method to request execute state. Returns TRUE if actual state is Starting or Execute. |
| FB_PackML | m_ReqStop | Method | Method to request stop state from the modules logic. Returns TRUE if actual state is Stopping or Stopped. |
| FB_PackML | m_ReqSuspend | Method | Method to request suspend state. Returns TRUE if actual state is Suspending or Suspended. |
| FB_PackML | m_ReqUnhold | Method | Method to request unhold state. Returns TRUE if actual state is NOT Holding and NOT Held. |
| FB_PackML | m_ReqUnsuspend | Method | Method to request unsuspend state. Returns TRUE if actual state is NOT Suspending and NOT Suspended. |
| FB_PackML | m_SetChildCommand | Method | Set child command |
| FB_PackML | m_UpdateStatus | Method | PackML status for an EM or unit.  Gets the PackML status of the child EMs |
| FB_PackML | p_bAlwStateChange | Property |  |
| FB_PackML | p_bCfgEnable | Property |  |
| FB_PackML | p_bStaEnabled | Property |  |
| FB_PackML | p_bStateComplete | Property |  |
| FB_PackML | p_bStateEntry | Property |  |
| FB_PackML | p_bSubStateEntry | Property |  |
| FB_PackML | p_eActCntrlCmd | Property |  |
| FB_PackML | p_eActMode | Property |  |
| FB_PackML | p_eActReqMode | Property |  |
| FB_PackML | p_eActReqState | Property |  |
| FB_PackML | p_eActState | Property |  |
| FB_PackML | p_eReqMode | Property |  |
| FB_PackML | p_itfStatusManager | Property |  |
| FB_PackML | p_nActReqSubState | Property |  |
| FB_PackML | p_nActSubState | Property |  |
| FB_PackML | p_tmStateTime | Property |  |
| FB_Base | p_sInstancePath | Property |  |

## Relationships

### Inheritance/Extension

- Extends: [FB_Base](FB_Base-%28POU%29-GBL)
## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_itfPackML_Parent` | `ITF_PackML_Parent` | `` | Interface to the parent Omac PackML |
| `i_stPackML_Command` | [ST_PackML_Command](ST_PackML_Command-%28DUT%29-GBL) | `` | Commands from a manager (Unit only) |

## Outputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `q_stStatus` | [ST_PackML_Status](ST_PackML_Status-%28DUT%29-GBL) | `` |  |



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
