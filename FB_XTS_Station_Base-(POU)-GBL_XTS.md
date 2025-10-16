# FB_XTS_Station_Base (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL_XTS](GBL_XTS-library)

Source: [GBL_XTS/POUs/5_Auxiliary/XTS/XTS_Station/FB_XTS_Station_Base.TcPOU](https://github.com/Gain-Automation-Technology/GBL_XTS/blob/main/GBL_XTS/POUs/5_Auxiliary/XTS/XTS_Station/FB_XTS_Station_Base.TcPOU)

## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [Locals](#locals)
- [Methods](#methods)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class FB_XTS_Station_Base {
        +i_stConfig: ST_FB_XTS_Station_Base_Config
        +i_bEnableStation: BOOL
        +i_itfXtsManager: ITF_XTS_Manager
        +i_bStaMotionAllowed: BOOL
        +m_AddMoverOnTheWay() BOOL
        +m_AddMoverToStation() BOOL
        +m_ClearMoverFromStation() BOOL
        +m_GetMoversOnTheGo() ARRAY [1..Param_XTS.s_nMaxNrOfMovers] OF ITF_CM_XTS_MoverStation;
        +m_Main()
        +m_SetStationBusy() BOOL
        +m_SetStationDone() BOOL
        +m_AddHmi(): BOOL
        +p_arrMoversNumberOnTheGo
        +p_bMoverAtStation
        +p_bStaMotionAllowed
    }

    class FB_Base {
    }

    FB_XTS_Station_Base --|> FB_Base : extends

    class ITF_XTS_Station_Base {
        <<interface>>
    }

    FB_XTS_Station_Base ..|> ITF_XTS_Station_Base : implements
```

## Relationships

### Inheritance/Extension

- Extends: `FB_Base`
### Interfaces/Implements

- Implements: `ITF_XTS_Station_Base`

## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_stConfig` |[ST_FB_XTS_Station_Base_Config](ST_FB_XTS_Station_Base_Config-%28DUT%29-GBL_XTS)| `` | / Reference to configuration of ST_CM_MotionGroup_Base_Config |
| `i_bEnableStation` |`BOOL`| `` |  |
| `i_itfXtsManager` |`ITF_XTS_Manager`| `` |  |
| `i_bStaMotionAllowed` |`BOOL`| `` |  |

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_itfMover` |`ITF_CM_XTS_MoverStation`| `` |  |
| `s_arrMoversOnTheGo` |`ARRAY [1..Param_XTS.s_nMaxNrOfMovers] OF ITF_CM_XTS_MoverStation`| `` | Movers on the way to this station. |
| `s_arrMoverNumbersOnTheGo` |`ARRAY [1..Param_XTS.s_nMaxNrOfMovers] OF INT`| `` |  |
| `s_nNumberOfMoversOnTheWay` |`INT`| `0` |  |
| `s_nMoverLoop` |`INT`| `` |  |
| `s_fCmdMoverPosition` |`LREAL`| `` |  |
| `s_bStaTrackReady` |`BOOL`| `` |  |


## Methods

<details>
<summary><strong>_m_Init</strong></summary>

Initialization, set initial data.

</details>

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

## Properties

<details>
<summary><strong>p_arrMoversNumberOnTheGo</strong></summary>

```st
PROPERTY p_arrMoversNumberOnTheGo : ARRAY [1..Param_XTS.s_nMaxNrOfMovers] OF INT;
```

</details>

<details>
<summary><strong>p_bMoverAtStation</strong></summary>

```st
PROPERTY p_bMoverAtStation : = &#39;call&#39;}
```

</details>

<details>
<summary><strong>p_bStaMotionAllowed</strong></summary>

```st
PROPERTY p_bStaMotionAllowed : = &#39;call&#39;}
```

</details>

<details>
<summary><strong>p_bStaStationEnabled</strong></summary>

```st
PROPERTY p_bStaStationEnabled : = &#39;call&#39;}
```

</details>

<details>
<summary><strong>p_bStaTrackReady</strong></summary>

```st
PROPERTY p_bStaTrackReady : = &#39;call&#39;}
```

</details>

<details>
<summary><strong>p_eMoverStatus</strong></summary>

```st
PROPERTY p_eMoverStatus : = &#39;call&#39;}
```

</details>

<details>
<summary><strong>p_eStationStatus</strong></summary>

```st
PROPERTY p_eStationStatus : = &#39;call&#39;}
```

</details>

<details>
<summary><strong>p_fCmdPositionMover</strong></summary>

```st
PROPERTY p_fCmdPositionMover : LREAL
```

</details>

<details>
<summary><strong>p_nMoverNr</strong></summary>

```st
PROPERTY p_nMoverNr : = &#39;call&#39;}
```

</details>

<details>
<summary><strong>p_nNumberOfMoverOnTheGo</strong></summary>

```st
PROPERTY p_nNumberOfMoverOnTheGo : = &#39;call&#39;}
```

</details>

<details>
<summary><strong>p_nStationNr</strong></summary>

```st
PROPERTY p_nStationNr : = &#39;call&#39;}
```

</details>

<details>
<summary><strong>p_rstConfig</strong></summary>

```st
PROPERTY p_rstConfig : REFERENCE TO ST_FB_XTS_Station_Base_Config
```

</details>

