
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

# ITF_FB_SeqControl (INTERFACE)

[Home](Home) · [Interfaces](Interfaces) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/Sequence/_DUTs/ITF_FB_SeqControl.TcIO](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/Sequence/_DUTs/ITF_FB_SeqControl.TcIO)

## Contents

- [Class Diagram](#class-diagram)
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
    }

    %% Styling
    classDef interfaceClass fill:#e1bee7,stroke:#8e24aa,stroke-width:2px,stroke-dasharray: 5 5
    class ITF_FB_SeqControl:::interfaceClass
```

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

