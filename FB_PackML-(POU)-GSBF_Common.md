
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/PackML/FB_PackML.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/PackML/FB_PackML.TcPOU)


# FB_PackML (FUNCTION_BLOCK)

## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [Outputs](#outputs)
- [InOuts](#inouts)
- [Properties](#properties)
- [Methods](#methods)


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

































## Inputs
| Method | Name | Type | Description |
| ------ | ---- | ---- | ----------- |
| `m_AddChild` | `i_itfChild` | `ITF_PackML_Child` |  |
| `m_ReqMode` | `i_eReqMode` | `E_PackML_Mode` |  |
| `m_SetChildCommand` | `i_eReqMode` | `E_PackML_Mode` |  |
| `m_SetChildCommand` | `i_stCntrlCmdBits` | `ST_PackML_CntrlCmdBits` |  |
| `m_SetChildCommand` | `i_bAlwStateChange` | `BOOL` |  |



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
