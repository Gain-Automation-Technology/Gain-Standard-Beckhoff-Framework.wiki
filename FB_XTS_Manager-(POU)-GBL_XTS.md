
<div style="margin-bottom: 12px;">
	<a href="../" style="text-decoration:none;">⬅️ Back to GBL_XTS Library</a>
</div>

# FB_XTS_Manager (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL_XTS](GBL_XTS-library)

Source: [GBL_XTS/POUs/5_Auxiliary/XTS/XTS_Manager/FB_XTS_Manager.TcPOU](https://github.com/Gain-Automation-Technology/GBL_XTS/blob/main/GBL_XTS/POUs/5_Auxiliary/XTS/XTS_Manager/FB_XTS_Manager.TcPOU)

## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Inputs](#inputs)
- [Methods](#methods)

## Class Diagram

```mermaid
classDiagram
    class FB_XTS_Manager {
        +m_AddMover()
        +m_AddStation()
        +m_CheckMoverPassStation()
        +m_ClearMoverFromStation()
        +m_GetMoverDestination()
        +m_GetMoverHasJob()
        +m_GetMoverITF()
        +m_GetMoversOnTheGo()
        +m_GetMoverStationNumber()
        +m_GetMoverStatus()
        +m_GetStationArrayIndex()
        +m_GetStationBasePosition()
        +m_GetStationEnabled()
        +m_GetStationItf()
        +m_GetStationMoverNr()
        +m_GetStationNoMovers()
        +m_GetStationNumber()
        +m_GetStationStatus()
        +m_Main()
        +m_SetMoverArrivedAtStation()
        +m_SetMoverAtStationToNextDestination()
        +m_SetMoverNewDestination()
        +p_fGapBetweenMovers
        +p_fTrackLenght
        +p_nStaNumberOfMovers
        +p_nStaNumberOfStations
        +i_fGapBetweenMovers : LREAL
        +i_itfXtsEnvironment : ITF_XTS_Environment
        +i_bXtsTrackReadyForControl : BOOL
    }

    class FB_Base {
    }

    FB_XTS_Manager --|> FB_Base : extends

    class ITF_XTS_Manager {
        <<interface>>
    }

    FB_XTS_Manager ..|> ITF_XTS_Manager : implements
```

## Total Members Overview

| Inherited from | Name | Type | Description |
|---------------|------|------|-------------|
| FB_XTS_Manager | m_AddMover | Method | Add mover |
| FB_XTS_Manager | m_AddStation | Method | Add station |
| FB_XTS_Manager | m_CheckMoverPassStation | Method | Check mover pass station |
| FB_XTS_Manager | m_ClearMoverFromStation | Method | Reset mover from station |
| FB_XTS_Manager | m_GetMoverDestination | Method | Get mover destination |
| FB_XTS_Manager | m_GetMoverHasJob | Method | Get mover has job |
| FB_XTS_Manager | m_GetMoverITF | Method | Get mover itf |
| FB_XTS_Manager | m_GetMoversOnTheGo | Method | Get movers on the go |
| FB_XTS_Manager | m_GetMoverStationNumber | Method | Get mover station number |
| FB_XTS_Manager | m_GetMoverStatus | Method | Get mover status |
| FB_XTS_Manager | m_GetStationArrayIndex | Method | Get station array index |
| FB_XTS_Manager | m_GetStationBasePosition | Method | Get station base position |
| FB_XTS_Manager | m_GetStationEnabled | Method | Get station enabled |
| FB_XTS_Manager | m_GetStationItf | Method | Get station itf |
| FB_XTS_Manager | m_GetStationMoverNr | Method | Get station mover nr |
| FB_XTS_Manager | m_GetStationNoMovers | Method | Get station no movers |
| FB_XTS_Manager | m_GetStationNumber | Method | Get station number |
| FB_XTS_Manager | m_GetStationStatus | Method | Get station status |
| FB_XTS_Manager | m_Main | Method | Main method of the FB |
| FB_XTS_Manager | m_SetMoverArrivedAtStation | Method | Set mover arrived at station |
| FB_XTS_Manager | m_SetMoverAtStationToNextDestination | Method | Set mover at station to next destination |
| FB_XTS_Manager | m_SetMoverNewDestination | Method | Set mover new destination |
| FB_XTS_Manager | p_fGapBetweenMovers | Property |  |
| FB_XTS_Manager | p_fTrackLenght | Property |  |
| FB_XTS_Manager | p_nStaNumberOfMovers | Property |  |
| FB_XTS_Manager | p_nStaNumberOfStations | Property |  |

## Relationships

### Inheritance/Extension

- Extends: `FB_Base`
## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_fGapBetweenMovers` |`LREAL`| `` |  |
| `i_itfXtsEnvironment` |`ITF_XTS_Environment`| `` |  |
| `i_bXtsTrackReadyForControl` |`BOOL`| `` |  |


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

