# ITF_FB_XTS_Manager (INTERFACE)

[Home](Home) · [Interfaces](Interfaces) · [GBL_XTS](GBL_XTS-library)

Source: [GBL_XTS/POUs/5_Auxiliary/XTS/XTS_Manager/DUTs/ITF_FB_XTS_Manager.TcIO](https://github.com/Gain-Automation-Technology/GBL_XTS/blob/main/GBL_XTS/POUs/5_Auxiliary/XTS/XTS_Manager/DUTs/ITF_FB_XTS_Manager.TcIO)

## Contents

- [Class Diagram](#class-diagram)
- [Methods](#methods)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class ITF_FB_XTS_Manager {
        <<interface>>
        +p_fGapBetweenMovers : LREAL
        +p_fTrackLenght : LREAL
        +p_nStaNumberOfMovers : INT
        +p_nStaNumberOfStations : INT
        +m_AddMover() BOOL
        +m_AddStation() BOOL
        +m_CheckMoverPassStation() BOOL
        +m_GetMoverDestination() INT
        +m_GetMoverHasJob() BOOL
        +m_GetMoverITF() ITF_CM_XTS_Mover
        +m_GetMoverStationNumber() INT
        +m_GetMoverStatus() E_CM_XTS_Mover_Status
        +m_GetStationBasePosition() LREAL
        +m_GetStationDone() BOOL
        +m_GetStationMotionAllowed() BOOL
        +m_GetStationMoverNr() INT
        +m_GetStationNoMovers() BOOL
        +m_SetMoverArrivedAtStation()
        +m_SetMoverNewDestination() BOOL
    }

    %% Styling
    classDef interfaceClass fill:#e1bee7,stroke:#8e24aa,stroke-width:2px,stroke-dasharray: 5 5
    class ITF_FB_XTS_Manager interfaceClass
```

## Methods

<details>
<summary><strong>m_AddMover</strong> → BOOL</summary>

Add mover

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_itfMover` | `ITF_CM_XTS_Mover` | INPUT |  |

#### Returns
**BOOL**
</details>

<details>
<summary><strong>m_AddStation</strong> → BOOL</summary>

Add station

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_itfStation` | `ITF_FB_XTS_Station_Base` | INPUT |  |

#### Returns
**BOOL**
</details>

<details>
<summary><strong>m_CheckMoverPassStation</strong> → BOOL</summary>

Check mover pass station

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_fActPos` | `LREAL` | INPUT |  |
| `i_fTargetPos` | `LREAL` | INPUT |  |
| `i_nStationIndex` | `INT` | INPUT |  |
| `q_fPositionMoverHitsTheStation` | `LREAL` | OUTPUT |  |

#### Returns
**BOOL**
</details>

<details>
<summary><strong>m_GetMoverDestination</strong> → INT</summary>

Get mover destination

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_nMoverNr` | `INT` | INPUT |  |

#### Returns
**INT**
</details>

<details>
<summary><strong>m_GetMoverHasJob</strong> → BOOL</summary>

Get mover has job

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_nMoverNr` | `INT` | INPUT |  |

#### Returns
**BOOL**
</details>

<details>
<summary><strong>m_GetMoverITF</strong> → ITF_CM_XTS_Mover</summary>

Get mover itf

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_nMoverNr` | `INT` | INPUT |  |

#### Returns
**ITF_CM_XTS_Mover**
</details>

<details>
<summary><strong>m_GetMoverStationNumber</strong> → INT</summary>

Get mover station number

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_nMoverNr` | `INT` | INPUT |  |

#### Returns
**INT**
</details>

<details>
<summary><strong>m_GetMoverStatus</strong> → E_CM_XTS_Mover_Status</summary>

Get mover status

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_nMoverNr` | `INT` | INPUT |  |

#### Returns
**E_CM_XTS_Mover_Status**
</details>

<details>
<summary><strong>m_GetStationBasePosition</strong> → LREAL</summary>

Get station base position

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_nStationNr` | `INT` | INPUT |  |

#### Returns
**LREAL**
</details>

<details>
<summary><strong>m_GetStationDone</strong> → BOOL</summary>

Get station done

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_nStationNr` | `INT` | INPUT |  |

#### Returns
**BOOL**
</details>

<details>
<summary><strong>m_GetStationMotionAllowed</strong> → BOOL</summary>

Get station motion allowed

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_nStationIndex` | `INT` | INPUT |  |

#### Returns
**BOOL**
</details>

<details>
<summary><strong>m_GetStationMoverNr</strong> → INT</summary>

Get station mover nr

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_nStationNr` | `INT` | INPUT |  |

#### Returns
**INT**
</details>

<details>
<summary><strong>m_GetStationNoMovers</strong> → BOOL</summary>

Get station no movers

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_nStationNr` | `INT` | INPUT |  |

#### Returns
**BOOL**
</details>

<details>
<summary><strong>m_SetMoverArrivedAtStation</strong></summary>

Set mover arrived at station

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_nMoverNr` | `INT` | INPUT |  |
| `i_nStationNr` | `INT` | INPUT |  |

</details>

<details>
<summary><strong>m_SetMoverNewDestination</strong> → BOOL</summary>

Set mover new destination

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_nMoverNr` | `INT` | INPUT |  |
| `i_nNextStation` | `INT` | INPUT |  |

#### Returns
**BOOL**
</details>

## Properties

<details>
<summary><strong>p_fGapBetweenMovers</strong></summary>

```st
PROPERTY p_fGapBetweenMovers : LREAL
```

**Access:** Read

</details>

<details>
<summary><strong>p_fTrackLenght</strong></summary>

```st
PROPERTY p_fTrackLenght : LREAL
```

**Access:** Read

</details>

<details>
<summary><strong>p_nStaNumberOfMovers</strong></summary>

```st
PROPERTY p_nStaNumberOfMovers : INT
```

**Access:** Read

</details>

<details>
<summary><strong>p_nStaNumberOfStations</strong></summary>

```st
PROPERTY p_nStaNumberOfStations : INT
```

**Access:** Read

</details>

