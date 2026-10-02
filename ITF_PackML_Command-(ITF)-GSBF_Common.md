[Home](Home) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/PackML/_DUTs/ITF_PackML_Command.TcIO](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/v1.5.0.0/GSBF_Common/POUs/5_Auxiliary/PackML/_DUTs/ITF_PackML_Command.TcIO)


# ITF_PackML_Command (ITF)

## Contents

- [Class Diagram](#class-diagram)
- [Methods](#methods)

## Class Diagram

```mermaid
classDiagram
    class ITF_PackML_Command {
        <<interface>>
        +m_ReqAbort() BOOL
        +m_ReqClear() BOOL
        +m_ReqComplete() BOOL
        +m_ReqHold() BOOL
        +m_ReqMode() BOOL
        +m_ReqReset() BOOL
        +m_ReqStart() BOOL
        +m_ReqStop() BOOL
        +m_ReqSuspend() BOOL
        +m_ReqUnhold() BOOL
        +m_ReqUnsuspend() BOOL
    }

    %% Styling
    classDef interfaceClass fill:#e1bee7,stroke:#8e24aa,stroke-width:2px,stroke-dasharray: 5 5
    class ITF_PackML_Command:::interfaceClass
```

## Methods

<details>
<summary><strong>m_ReqAbort</strong> → BOOL</summary>

Method to request abort state.
Returns TRUE if actual state is Aborting or Aborted.

#### Returns
**BOOL** - Method to request abort state.
Returns TRUE if actual state is Aborting or Aborted.
</details>

<details>
<summary><strong>m_ReqClear</strong> → BOOL</summary>

Method to request clear state.
Returns TRUE if actual state is NOT Aborting and NOT Aborted.

#### Returns
**BOOL** - Method to request clear state.
Returns TRUE if actual state is NOT Aborting and NOT Aborted.
</details>

<details>
<summary><strong>m_ReqComplete</strong> → BOOL</summary>

Method to request complete state.
Returns TRUE if actual state is Completing or Completed.

#### Returns
**BOOL** - Method to request complete state.
Returns TRUE if actual state is Completing or Completed.
</details>

<details>
<summary><strong>m_ReqHold</strong> → BOOL</summary>

Method to request hold state.
Returns TRUE if actual state is Holding or Held.

#### Returns
**BOOL** - Method to request hold state.
Returns TRUE if actual state is Holding or Held.
</details>

<details>
<summary><strong>m_ReqMode</strong> → BOOL</summary>

Method to request a PackML mode.
Returns TRUE if actual mode is equal to requested mode.

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_eReqMode` | [E_PackML_Mode](E_PackML_Mode-%28DUT%29-GSBF_Common) | INPUT | Request mode |

#### Returns
**BOOL** - Method to request a PackML mode.
Returns TRUE if actual mode is equal to requested mode.
</details>

<details>
<summary><strong>m_ReqReset</strong> → BOOL</summary>

Method to request reset state.
Returns TRUE if actual state is Resetting or IDLE.

#### Returns
**BOOL** - Method to request reset state.
Returns TRUE if actual state is Resetting or IDLE.
</details>

<details>
<summary><strong>m_ReqStart</strong> → BOOL</summary>

Method to request execute state.
Returns TRUE if actual state is Starting or Execute.

#### Returns
**BOOL** - Method to request execute state.
Returns TRUE if actual state is Starting or Execute.
</details>

<details>
<summary><strong>m_ReqStop</strong> → BOOL</summary>

Method to request stop state.
Returns TRUE if actual state is Stopping or Stopped.

#### Returns
**BOOL** - Method to request stop state.
Returns TRUE if actual state is Stopping or Stopped.
</details>

<details>
<summary><strong>m_ReqSuspend</strong> → BOOL</summary>

Method to request suspend state.
Returns TRUE if actual state is Suspending or Suspended.

#### Returns
**BOOL** - Method to request suspend state.
Returns TRUE if actual state is Suspending or Suspended.
</details>

<details>
<summary><strong>m_ReqUnhold</strong> → BOOL</summary>

Method to request unhold state.
Returns TRUE if actual state is NOT Holding and NOT Held.

#### Returns
**BOOL** - Method to request unhold state.
Returns TRUE if actual state is NOT Holding and NOT Held.
</details>

<details>
<summary><strong>m_ReqUnsuspend</strong> → BOOL</summary>

Method to request unsuspend state.
Returns TRUE if actual state is NOT Suspending and NOT Suspended.

#### Returns
**BOOL** - Method to request unsuspend state.
Returns TRUE if actual state is NOT Suspending and NOT Suspended.
</details>

