
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

# ITF_PackML_Command (INTERFACE)

[Home](Home) · [Interfaces](Interfaces) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/PackML/_DUTs/ITF_PackML_Command.TcIO](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/PackML/_DUTs/ITF_PackML_Command.TcIO)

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
    class ITF_PackML_Command interfaceClass
```

## Methods

<details>
<summary><strong>m_ReqAbort</strong> → BOOL</summary>

Req abort

#### Returns
**BOOL**
</details>

<details>
<summary><strong>m_ReqClear</strong> → BOOL</summary>

Req clear

#### Returns
**BOOL**
</details>

<details>
<summary><strong>m_ReqComplete</strong> → BOOL</summary>

Req complete

#### Returns
**BOOL**
</details>

<details>
<summary><strong>m_ReqHold</strong> → BOOL</summary>

Req hold

#### Returns
**BOOL**
</details>

<details>
<summary><strong>m_ReqMode</strong> → BOOL</summary>

Req mode

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_eReqMode` | [E_PackML_Mode](E_PackML_Mode-%28DUT%29-GSBF_Common) | INPUT |  |

#### Returns
**BOOL**
</details>

<details>
<summary><strong>m_ReqReset</strong> → BOOL</summary>

Req reset

#### Returns
**BOOL**
</details>

<details>
<summary><strong>m_ReqStart</strong> → BOOL</summary>

Req start

#### Returns
**BOOL**
</details>

<details>
<summary><strong>m_ReqStop</strong> → BOOL</summary>

Req stop

#### Returns
**BOOL**
</details>

<details>
<summary><strong>m_ReqSuspend</strong> → BOOL</summary>

Req suspend

#### Returns
**BOOL**
</details>

<details>
<summary><strong>m_ReqUnhold</strong> → BOOL</summary>

Req unhold

#### Returns
**BOOL**
</details>

<details>
<summary><strong>m_ReqUnsuspend</strong> → BOOL</summary>

Req unsuspend

#### Returns
**BOOL**
</details>

