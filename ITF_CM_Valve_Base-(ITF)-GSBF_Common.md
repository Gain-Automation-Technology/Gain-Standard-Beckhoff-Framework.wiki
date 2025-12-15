
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

# ITF_CM_Valve_Base (INTERFACE)

[Home](Home) · [Interfaces](Interfaces) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/4_Control_Modules/Valve/CM_Valve_Base/_DUTs/ITF_CM_Valve_Base.TcIO](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Valve/CM_Valve_Base/_DUTs/ITF_CM_Valve_Base.TcIO)

## Contents

- [Class Diagram](#class-diagram)
- [Methods](#methods)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class ITF_CM_Valve_Base {
        <<interface>>
        +p_bStaPosOff : BOOL
        +p_bStaPosOn : BOOL
        +p_bStaPosReleased : BOOL
        +m_Off() BOOL
        +m_On() BOOL
        +m_Release() BOOL
    }

    %% Styling
    classDef interfaceClass fill:#e1bee7,stroke:#8e24aa,stroke-width:2px,stroke-dasharray: 5 5
    class ITF_CM_Valve_Base:::interfaceClass
```

## Methods

<details>
<summary><strong>m_Off</strong> → BOOL</summary>

Auto-generated description for Off (returns BOOL).

#### Returns
**BOOL** - s BOOL).
</details>

<details>
<summary><strong>m_On</strong> → BOOL</summary>

Auto-generated description for On (returns BOOL).

#### Returns
**BOOL** - s BOOL).
</details>

<details>
<summary><strong>m_Release</strong> → BOOL</summary>

Auto-generated description for Release (returns BOOL).

#### Returns
**BOOL** - s BOOL).
</details>

## Properties

<details>
<summary><strong>p_bStaPosOff</strong> : BOOL</summary>

Get the status of the valve when in OFF position. Returns TRUE when valve in OFF position, return FALSE when valve is not in OFF Position

```st
PROPERTY p_bStaPosOff : BOOL
```

**Access:** Read

</details>

<details>
<summary><strong>p_bStaPosOn</strong> : BOOL</summary>

Get the status of the valve when in ON position. Returns TRUE when valve in ON position, return FALSE when valve is not in ON Position

```st
PROPERTY p_bStaPosOn : BOOL
```

**Access:** Read

</details>

<details>
<summary><strong>p_bStaPosReleased</strong> : BOOL</summary>

Get the status of the valve when released. Returns TRUE when valve is released, return FALSE when valve is not released

```st
PROPERTY p_bStaPosReleased : BOOL
```

**Access:** Read

</details>

