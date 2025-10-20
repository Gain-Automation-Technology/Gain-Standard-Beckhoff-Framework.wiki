
<div style="margin-bottom: 12px;">
	<a href="../" style="text-decoration:none;">⬅️ Back to GBL_XTS Library</a>
</div>

# FB_XTS_Station_Base (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL_XTS](GBL_XTS-library)

Source: [GBL_XTS/POUs/5_Auxiliary/XTS/XTS_Station/FB_XTS_Station_Base.TcPOU](https://github.com/Gain-Automation-Technology/GBL_XTS/blob/main/GBL_XTS/POUs/5_Auxiliary/XTS/XTS_Station/FB_XTS_Station_Base.TcPOU)

## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Inputs](#inputs)
- [Methods](#methods)

## Class Diagram

```mermaid
classDiagram
    class FB_XTS_Station_Base {
        +m_AddMoverOnTheWay()
        +m_AddMoverToStation()
        +m_ClearMoverFromStation()
        +m_GetMoversOnTheGo()
        +m_Main()
        +m_SetStationBusy()
        +m_SetStationDone()
        +p_arrMoversNumberOnTheGo
        +p_bMoverAtStation
        +p_bStaMotionAllowed
        +p_bStaStationEnabled
        +p_bStaTrackReady
        +p_eMoverStatus
        +p_eStationStatus
        +p_fCmdPositionMover
        +p_nMoverNr
        +p_nNumberOfMoverOnTheGo
        +p_nStationNr
        +p_rstConfig
        +i_stConfig : ST_FB_XTS_Station_Base_Config
        +i_bEnableStation : BOOL
        +i_itfXtsManager : ITF_XTS_Manager
        +i_bStaMotionAllowed : BOOL
    }

    class FB_Base {
    }

    FB_XTS_Station_Base --|> FB_Base : extends

    class ITF_XTS_Station_Base {
        <<interface>>
    }

    FB_XTS_Station_Base ..|> ITF_XTS_Station_Base : implements
```

## Total Members Overview

| Inherited from | Name | Type | Description |
|---------------|------|------|-------------|
| FB_XTS_Station_Base | m_AddMoverOnTheWay | Method | Add mover on the way |
| FB_XTS_Station_Base | m_AddMoverToStation | Method | Add mover to station |
| FB_XTS_Station_Base | m_ClearMoverFromStation | Method | Reset mover from station |
| FB_XTS_Station_Base | m_GetMoversOnTheGo | Method | Get movers on the go |
| FB_XTS_Station_Base | m_Main | Method | Main method of the FB |
| FB_XTS_Station_Base | m_SetStationBusy | Method | Set station busy |
| FB_XTS_Station_Base | m_SetStationDone | Method | Set station done |
| FB_XTS_Station_Base | p_arrMoversNumberOnTheGo | Property |  |
| FB_XTS_Station_Base | p_bMoverAtStation | Property |  |
| FB_XTS_Station_Base | p_bStaMotionAllowed | Property |  |
| FB_XTS_Station_Base | p_bStaStationEnabled | Property |  |
| FB_XTS_Station_Base | p_bStaTrackReady | Property |  |
| FB_XTS_Station_Base | p_eMoverStatus | Property |  |
| FB_XTS_Station_Base | p_eStationStatus | Property |  |
| FB_XTS_Station_Base | p_fCmdPositionMover | Property |  |
| FB_XTS_Station_Base | p_nMoverNr | Property |  |
| FB_XTS_Station_Base | p_nNumberOfMoverOnTheGo | Property |  |
| FB_XTS_Station_Base | p_nStationNr | Property |  |
| FB_XTS_Station_Base | p_rstConfig | Property |  |

## Relationships

### Inheritance/Extension

- Extends: `FB_Base`
## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_stConfig` |[ST_FB_XTS_Station_Base_Config](ST_FB_XTS_Station_Base_Config-%28DUT%29-GBL_XTS)| `` | / Reference to configuration of ST_CM_MotionGroup_Base_Config |
| `i_bEnableStation` |`BOOL`| `` |  |
| `i_itfXtsManager` |`ITF_XTS_Manager`| `` |  |
| `i_bStaMotionAllowed` |`BOOL`| `` |  |


## Methods

<details>
<summary><strong>m_AddMoverOnTheWay</strong> → BOOL</summary>

Add mover on the way

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_itfMover` | `ITF_CM_XTS_MoverStation` | INPUT |  |

#### Returns
**BOOL**

</details>

<details>
<summary><strong>m_AddMoverToStation</strong> → BOOL</summary>

Add mover to station

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_itfMover` | `ITF_CM_XTS_MoverStation` | INPUT |  |

#### Returns
**BOOL**

</details>

<details>
<summary><strong>m_ClearMoverFromStation</strong> → BOOL</summary>

Reset mover from station

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_itfMover` | `ITF_CM_XTS_MoverStation` | INPUT |  |

#### Returns
**BOOL**

</details>

<details>
<summary><strong>m_GetMoversOnTheGo</strong> → ARRAY [1..Param_XTS.s_nMaxNrOfMovers] OF ITF_CM_XTS_MoverStation;</summary>

Get movers on the go

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `q_nNumberOfMoversOnTheGo` | `INT` | OUTPUT |  |

#### Returns
**ARRAY [1..Param_XTS.s_nMaxNrOfMovers] OF ITF_CM_XTS_MoverStation;**

</details>

<details>
<summary><strong>m_Main</strong></summary>

Main method of the FB

</details>

<details>
<summary><strong>m_SetStationBusy</strong> → BOOL</summary>

Set station busy

#### Returns
**BOOL**

</details>

<details>
<summary><strong>m_SetStationDone</strong> → BOOL</summary>

Set station done

#### Returns
**BOOL**

</details>

