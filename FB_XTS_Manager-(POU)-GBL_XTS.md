# FB_XTS_Manager (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL_XTS](GBL_XTS-library)

Source: [GBL_XTS/POUs/5_Auxiliary/XTS/XTS_Manager/FB_XTS_Manager.TcPOU](https://github.com/Gain-Automation-Technology/GBL_XTS/blob/main/GBL_XTS/POUs/5_Auxiliary/XTS/XTS_Manager/FB_XTS_Manager.TcPOU)

## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [Locals](#locals)
- [Methods](#methods)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class FB_XTS_Manager {
        +i_fGapBetweenMovers: LREAL
        +i_itfXtsEnvironment: ITF_XTS_Environment
        +i_bXtsTrackReadyForControl: BOOL
        +m_AddMover() BOOL
        +m_AddStation() BOOL
        +m_CheckMoverPassStation() BOOL
        +m_ClearMoverFromStation() BOOL
        +m_GetMoverDestination() INT
        +m_GetMoverHasJob() BOOL
        +m_GetMoverITF() ITF_CM_XTS_Mover
        +m_GetMoversOnTheGo() BOOL
        +m_GetMoverStationNumber() INT
        +m_GetMoverStatus() E_CM_XTS_Mover_Status
        +m_GetStationArrayIndex() BOOL
        +m_GetStationBasePosition() LREAL
        +m_GetStationEnabled() BOOL
        +m_GetStationItf() ITF_XTS_Station_Base
        +m_GetStationMoverNr() INT
        +m_GetStationNoMovers() BOOL
        +m_GetStationNumber() INT
        +m_GetStationStatus() E_XTS_StationStatus
        +m_Main()
        +m_SetMoverArrivedAtStation()
        +m_AddHmi(): BOOL
        +p_fGapBetweenMovers
        +p_fTrackLenght
        +p_nStaNumberOfMovers
    }

    class FB_Base {
    }

    FB_XTS_Manager --|> FB_Base : extends

    class ITF_XTS_Manager {
        <<interface>>
    }

    FB_XTS_Manager ..|> ITF_XTS_Manager : implements
```

## Relationships

### Inheritance/Extension

- Extends: `FB_Base`
### Interfaces/Implements

- Implements: `ITF_XTS_Manager`

## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_fGapBetweenMovers` |`LREAL`| `` |  |
| `i_itfXtsEnvironment` |`ITF_XTS_Environment`| `` |  |
| `i_bXtsTrackReadyForControl` |`BOOL`| `` |  |

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_arrStations` |`ARRAY [1..Param_XTS.s_nMaxNrOfStations] OF ITF_XTS_Station_Base`| `` |  |
| `s_arrMovers` |`ARRAY [1..Param_XTS.s_nMaxNrOfMovers] OF ITF_CM_XTS_Mover`| `` |  |
| `s_arrMoverBusy` |`ARRAY [1..Param_XTS.s_nMaxNrOfMovers] OF BOOL`| `` |  |
| `s_nActNumberOfStations` |`INT`| `` |  |
| `s_nActNumberOfMovers` |`INT`| `` |  |
| `s_nStationLoop` |`INT`| `` |  |
| `s_nMoverLoop` |`INT`| `` |  |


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
| `i_itfStation` | `ITF_XTS_Station_Base` | INPUT |  |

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
<summary><strong>m_ClearMoverFromStation</strong> → BOOL</summary>

Reset mover from station

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_nStationNr` | `INT` | INPUT |  |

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
<summary><strong>m_GetMoversOnTheGo</strong> → BOOL</summary>

Get movers on the go

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_nStationNr` | `INT` | INPUT |  |

#### Returns
**BOOL**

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
<summary><strong>m_GetStationArrayIndex</strong> → BOOL</summary>

Get station array index

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_nStationNr` | `INT` | INPUT |  |
| `q_nStaIndexNr` | `INT` | OUTPUT |  |

#### Returns
**BOOL**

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
<summary><strong>m_GetStationEnabled</strong> → BOOL</summary>

Get station enabled

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_nStationNr` | `INT` | INPUT |  |

#### Returns
**BOOL**

</details>

<details>
<summary><strong>m_GetStationItf</strong> → ITF_XTS_Station_Base</summary>

Get station itf

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_nStationNr` | `INT` | INPUT |  |

#### Returns
**ITF_XTS_Station_Base**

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
<summary><strong>m_GetStationNumber</strong> → INT</summary>

Get station number

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_nStationIndex` | `INT` | INPUT |  |

#### Returns
**INT**

</details>

<details>
<summary><strong>m_GetStationStatus</strong> → E_XTS_StationStatus</summary>

Get station status

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_nStationNr` | `INT` | INPUT |  |

#### Returns
**E_XTS_StationStatus**

</details>

<details>
<summary><strong>m_Main</strong></summary>

Main method of the FB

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
<summary><strong>m_SetMoverAtStationToNextDestination</strong> → BOOL</summary>

Set mover at station to next destination

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_nStationNr` | `INT` | INPUT |  |
| `i_nNextDestination` | `INT` | INPUT |  |

#### Returns
**BOOL**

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

</details>

<details>
<summary><strong>p_fTrackLenght</strong></summary>

```st
PROPERTY p_fTrackLenght : LREAL
```

</details>

<details>
<summary><strong>p_nStaNumberOfMovers</strong></summary>

```st
PROPERTY p_nStaNumberOfMovers : INT
```

</details>

<details>
<summary><strong>p_nStaNumberOfStations</strong></summary>

```st
PROPERTY p_nStaNumberOfStations : INT
```

</details>

