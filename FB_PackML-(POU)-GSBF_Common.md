[Home](Home) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/PackML/FB_PackML.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/v1.5.0.0/GSBF_Common/POUs/5_Auxiliary/PackML/FB_PackML.TcPOU)


# FB_PackML (FUNCTION_BLOCK)



## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [Outputs](#outputs)
- [Properties](#properties)
- [Methods](#methods)


## Class Diagram
```mermaid
classDiagram
    class FB_PackML {
        +i_itfPackML_Parent : ITF_PackML_Parent
        +i_stPackML_Command : ST_PackML_Command
        +q_stStatus : ST_PackML_Status
        +p_bAlwStateChange : BOOL
        +p_bCfgEnable : BOOL
        +p_bStaEnabled : BOOL
        +p_bStateComplete : BOOL
        +p_bStateEntry : BOOL
        +p_bSubStateEntry : BOOL
        +p_eActCntrlCmd : E_PackML_CntrlCmd
        +p_eActMode : E_PackML_Mode
        +p_eActReqMode : E_PackML_Mode
        +p_eActReqState : E_PackML_State
        +p_eActState : E_PackML_State
        +p_eReqMode : E_PackML_Mode
        +p_itfStatusManager : ITF_PackML_StatusManager
        +p_nActReqSubState : INT
        +p_nActSubState : INT
        +p_tmStateTime : TIME
        +p_sInstancePath : T_MaxString [FB_Base]
        +m_AddChild() : BOOL
        +m_Main()
        +m_ReqAbort() : BOOL
        +m_ReqClear() : BOOL
        +m_ReqCommand() : BOOL
        +m_ReqComplete() : BOOL
        +m_ReqHold() : BOOL
        +m_ReqMode() : BOOL
        +m_ReqReset() : BOOL
        +m_ReqStart() : BOOL
        +m_ReqStop() : BOOL
        +m_ReqSuspend() : BOOL
        +m_ReqUnhold() : BOOL
        +m_ReqUnsuspend() : BOOL
        +m_SetChildCommand() : BOOL
        +m_UpdateStatus()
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
| Name | Type | Inherited From | Description |
| ---- | ---- | -------------- | ----------- |
| `i_itfPackML_Parent` | `ITF_PackML_Parent` |  | Interface to the parent Omac PackML |
| `i_stPackML_Command` | `ST_PackML_Command` |  | Commands from a manager (Unit only) |




## Outputs
| Name | Type | Inherited From | Description |
| ---- | ---- | -------------- | ----------- |
| `q_stStatus` | `ST_PackML_Status` |  | Status |







## Properties
| Name | Type | Inherited From | Description |
| ---- | ---- | ---------- | ----------- |
| `p_bAlwStateChange` | `BOOL` |  | State change allowed. |
| `p_bCfgEnable` | `BOOL` |  | PackML enabled configuration. |
| `p_bStaEnabled` | `BOOL` |  | PackML enabled status. |
| `p_bStateComplete` | `BOOL` |  | State complete flag. |
| `p_bStateEntry` | `BOOL` |  | State entry pulse. |
| `p_bSubStateEntry` | `BOOL` |  | Sub-state entry pulse. |
| `p_eActCntrlCmd` | `E_PackML_CntrlCmd` |  | Actual PackML control command. |
| `p_eActMode` | `E_PackML_Mode` |  | Actual PackML mode. |
| `p_eActReqMode` | `E_PackML_Mode` |  | Requested PackML mode. |
| `p_eActReqState` | `E_PackML_State` |  | Requested PackML state. |
| `p_eActState` | `E_PackML_State` |  | Actual PackML state. |
| `p_eReqMode` | `E_PackML_Mode` |  | Requested PackML mode. |
| `p_itfStatusManager` | `ITF_PackML_StatusManager` |  | PackML status manager interface. |
| `p_nActReqSubState` | `INT` |  | Requested sub-state number. |
| `p_nActSubState` | `INT` |  | Actual sub-state number. |
| `p_tmStateTime` | `TIME` |  | Time in current state. |
| `p_sInstancePath` | `T_MaxString` | FB_Base | Instance path of this FB. |

## Methods
<details>
<summary><strong>m_AddChild</strong> → BOOL</summary>

Auto-generated description for AddChild (returns BOOL).
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_itfChild` | `ITF_PackML_Child` | INPUT | Child interface |
#### Returns
**BOOL**
</details>
<details>
<summary><strong>m_Main</strong></summary>

PackML control and handling.<br>Handles<br>- External commands<br>- mode requests, <br>- state control, <br>- alarm actions to PackML commands<br>- and PackML commands of the child EMs
</details>
<details>
<summary><strong>m_ReqAbort</strong> → BOOL</summary>

Method to request abort state.<br>Returns TRUE if actual state is Aborting or Aborted.
#### Returns
**BOOL**
</details>
<details>
<summary><strong>m_ReqClear</strong> → BOOL</summary>

Method to request clear state.<br>Returns TRUE if actual state is NOT Aborting and NOT Aborted.
#### Returns
**BOOL**
</details>
<details>
<summary><strong>m_ReqCommand</strong> → BOOL</summary>

Auto-generated description for ReqCommand (returns BOOL).
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_eCntrlCmd` | `E_PackML_CntrlCmd` | INPUT |  |
#### Returns
**BOOL**
</details>
<details>
<summary><strong>m_ReqComplete</strong> → BOOL</summary>

Method to request complete state.<br>Returns TRUE if actual state is Completing or Completed.
#### Returns
**BOOL**
</details>
<details>
<summary><strong>m_ReqHold</strong> → BOOL</summary>

Method to request hold state.<br>Returns TRUE if actual state is Holding or Held.
#### Returns
**BOOL**
</details>
<details>
<summary><strong>m_ReqMode</strong> → BOOL</summary>

Method to request a PackML mode.<br>Returns TRUE if actual mode is equal to requested mode.
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_eReqMode` | `E_PackML_Mode` | INPUT | Request mode |
#### Returns
**BOOL**
</details>
<details>
<summary><strong>m_ReqReset</strong> → BOOL</summary>

Method to request reset state.<br>Returns TRUE if actual state is Resetting or IDLE.
#### Returns
**BOOL**
</details>
<details>
<summary><strong>m_ReqStart</strong> → BOOL</summary>

Method to request execute state.<br>Returns TRUE if actual state is Starting or Execute.
#### Returns
**BOOL**
</details>
<details>
<summary><strong>m_ReqStop</strong> → BOOL</summary>

Method to request stop state from the modules logic.<br>Returns TRUE if actual state is Stopping or Stopped.
#### Returns
**BOOL**
</details>
<details>
<summary><strong>m_ReqSuspend</strong> → BOOL</summary>

Method to request suspend state.<br>Returns TRUE if actual state is Suspending or Suspended.
#### Returns
**BOOL**
</details>
<details>
<summary><strong>m_ReqUnhold</strong> → BOOL</summary>

Method to request unhold state.<br>Returns TRUE if actual state is NOT Holding and NOT Held.
#### Returns
**BOOL**
</details>
<details>
<summary><strong>m_ReqUnsuspend</strong> → BOOL</summary>

Method to request unsuspend state.<br>Returns TRUE if actual state is NOT Suspending and NOT Suspended.
#### Returns
**BOOL**
</details>
<details>
<summary><strong>m_SetChildCommand</strong> → BOOL</summary>

Auto-generated description for SetChildCommand (returns BOOL).
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_eReqMode` | `E_PackML_Mode` | INPUT | Request mode |
| `i_stCntrlCmdBits` | `ST_PackML_CntrlCmdBits` | INPUT | Cntrl command bits |
| `i_bAlwStateChange` | `BOOL` | INPUT | Alw state change |
#### Returns
**BOOL**
</details>
<details>
<summary><strong>m_UpdateStatus</strong></summary>

PackML status for an EM or unit. <br>Gets the PackML status of the child EMs
</details>
