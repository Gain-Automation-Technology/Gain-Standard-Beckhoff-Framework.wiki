
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

# ITF_PackML_Data (INTERFACE)

[Home](Home) · [Interfaces](Interfaces) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/PackML/_DUTs/ITF_PackML_Data.TcIO](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/PackML/_DUTs/ITF_PackML_Data.TcIO)

## Contents

- [Class Diagram](#class-diagram)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class ITF_PackML_Data {
        <<interface>>
        +p_bAlwStateChange : BOOL
        +p_bCfgEnable : BOOL
        +p_bStateComplete : BOOL
        +p_bStateEntry : BOOL
        +p_bSubStateEntry : BOOL
        +p_eActCntrlCmd : E_PackML_CntrlCmd
        +p_eActMode : E_PackML_Mode
        +p_eActReqMode : E_PackML_Mode
        +p_eActReqState : E_PackML_State
        +p_eActState : E_PackML_State
        +p_eReqMode : E_PackML_Mode
        +p_nActReqSubState : INT
        +p_nActSubState : INT
        +p_tmStateTime : TIME
    }

    %% Styling
    classDef interfaceClass fill:#e1bee7,stroke:#8e24aa,stroke-width:2px,stroke-dasharray: 5 5
    class ITF_PackML_Data interfaceClass
```

## Properties

<details>
<summary><strong>p_bAlwStateChange</strong> : BOOL</summary>

```st
PROPERTY p_bAlwStateChange : BOOL
```

**Access:** Read

</details>

<details>
<summary><strong>p_bCfgEnable</strong> : BOOL</summary>

```st
PROPERTY p_bCfgEnable : BOOL
```

**Access:** Read/Write

</details>

<details>
<summary><strong>p_bStateComplete</strong> : BOOL</summary>

```st
PROPERTY p_bStateComplete : BOOL
```

**Access:** Read

</details>

<details>
<summary><strong>p_bStateEntry</strong> : BOOL</summary>

```st
PROPERTY p_bStateEntry : BOOL
```

**Access:** Read

</details>

<details>
<summary><strong>p_bSubStateEntry</strong> : BOOL</summary>

```st
PROPERTY p_bSubStateEntry : BOOL
```

**Access:** Read

</details>

<details>
<summary><strong>p_eActCntrlCmd</strong></summary>

```st
PROPERTY p_eActCntrlCmd
```

**Access:** Read

</details>

<details>
<summary><strong>p_eActMode</strong></summary>

```st
PROPERTY p_eActMode
```

**Access:** Read

</details>

<details>
<summary><strong>p_eActReqMode</strong></summary>

```st
PROPERTY p_eActReqMode
```

**Access:** Read

</details>

<details>
<summary><strong>p_eActReqState</strong></summary>

```st
PROPERTY p_eActReqState
```

**Access:** Read

</details>

<details>
<summary><strong>p_eActState</strong></summary>

```st
PROPERTY p_eActState
```

**Access:** Read

</details>

<details>
<summary><strong>p_eReqMode</strong></summary>

```st
PROPERTY p_eReqMode
```

**Access:** Read

</details>

<details>
<summary><strong>p_nActReqSubState</strong> : INT</summary>

```st
PROPERTY p_nActReqSubState : INT
```

**Access:** Read

</details>

<details>
<summary><strong>p_nActSubState</strong> : INT</summary>

```st
PROPERTY p_nActSubState : INT
```

**Access:** Read

</details>

<details>
<summary><strong>p_tmStateTime</strong> : TIME</summary>

```st
PROPERTY p_tmStateTime : TIME
```

**Access:** Read

</details>

