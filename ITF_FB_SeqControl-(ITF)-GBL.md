
<div style="margin-bottom: 12px;">
	<a href="GBL-library" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

# ITF_FB_SeqControl (INTERFACE)

[Home](Home) · [Interfaces](Interfaces) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/Sequence/_DUTs/ITF_FB_SeqControl.TcIO](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/Sequence/_DUTs/ITF_FB_SeqControl.TcIO)

## Contents

- [Class Diagram](#class-diagram)
- [Methods](#methods)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class ITF_FB_SeqControl {
        <<interface>>
        +p_bStaEntry : BOOL
        +p_bStaError : BOOL
        +p_bStaIdle : BOOL
        +p_bStaReady : BOOL
        +p_nActStep : INT
        +p_rstaHistory : REFERENCE TO ARRAY[1..10] OF T_MaxString
        +p_sActStep : T_MaxString
        +p_tmStepTime : TIME
        +m_getResult() ITF_FB_SeqControl
        +m_ReqStep()
        +m_Update()
    }

    %% Styling
    classDef interfaceClass fill:#e1bee7,stroke:#8e24aa,stroke-width:2px,stroke-dasharray: 5 5
    class ITF_FB_SeqControl interfaceClass
```

## Methods

<details>
<summary><strong>m_getResult</strong> → <a href="ITF_FB_SeqControl-%28ITF%29-GBL">ITF_FB_SeqControl</a></summary>

Update the sequencer and get an interface to the sequencer
Call this method after te CASE structure
The interface can be uses as result of a procedure call

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_sActSeqStep` | `STRING` | INPUT | String value of requested step, only used for stephistory. Use {attribute 'to_string'} by ENUM of sequencesteps |
| `i_bDisableLogger` | `BOOL` | INPUT | Disable logging to global logger |

#### Returns
**[ITF_FB_SeqControl](ITF_FB_SeqControl-%28ITF%29-GBL)**
</details>

<details>
<summary><strong>m_ReqStep</strong></summary>

Method for changing actual step to requested step.

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_nStep` | `INT` | INPUT |  |

</details>

<details>
<summary><strong>m_Update</strong></summary>

Update the logger
Call this method after te CASE structure

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_sActSeqStep` | `STRING` | INPUT | String value of requested step, only used for stephistory. Use {attribute 'to_string'} by ENUM of sequencesteps |
| `i_bDisableLogger` | `BOOL` | INPUT | Disable logging to global logger |

</details>

## Properties

<details>
<summary><strong>p_bStaEntry</strong> : BOOL</summary>

Entry of step is active, First pc scan a sequencer step is called

```st
PROPERTY p_bStaEntry : BOOL
```

**Access:** Read

</details>

<details>
<summary><strong>p_bStaError</strong> : BOOL</summary>

Entry of step is active, First pc scan a sequencer step is called

```st
PROPERTY p_bStaError : BOOL
```

**Access:** Read

</details>

<details>
<summary><strong>p_bStaIdle</strong> : BOOL</summary>

Idle step is active

```st
PROPERTY p_bStaIdle : BOOL
```

**Access:** Read

</details>

<details>
<summary><strong>p_bStaReady</strong> : BOOL</summary>

Entry of step is active, First pc scan a sequencer step is called

```st
PROPERTY p_bStaReady : BOOL
```

**Access:** Read

</details>

<details>
<summary><strong>p_nActStep</strong> : INT</summary>

Active step number

```st
PROPERTY p_nActStep : INT
```

**Access:** Read

</details>

<details>
<summary><strong>p_rstaHistory</strong> : REFERENCE TO ARRAY[1..10] OF T_MaxString</summary>

Active step time

```st
PROPERTY p_rstaHistory : REFERENCE TO ARRAY[1..10] OF T_MaxString
```

**Access:** Read

</details>

<details>
<summary><strong>p_sActStep</strong> : T_MaxString</summary>

Active step name

```st
PROPERTY p_sActStep : T_MaxString
```

**Access:** Read

</details>

<details>
<summary><strong>p_tmStepTime</strong> : TIME</summary>

Active step time

```st
PROPERTY p_tmStepTime : TIME
```

**Access:** Read

</details>

