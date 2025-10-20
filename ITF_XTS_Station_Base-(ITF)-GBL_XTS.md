
<div style="margin-bottom: 12px;">
	<a href="../" style="text-decoration:none;">⬅️ Back to GBL_XTS Library</a>
</div>

# ITF_XTS_Station_Base (INTERFACE)

[Home](Home) · [Interfaces](Interfaces) · [GBL_XTS](GBL_XTS-library)

Source: [GBL_XTS/POUs/5_Auxiliary/XTS/XTS_Station/DUTs/ITF_XTS_Station_Base.TcIO](https://github.com/Gain-Automation-Technology/GBL_XTS/blob/main/GBL_XTS/POUs/5_Auxiliary/XTS/XTS_Station/DUTs/ITF_XTS_Station_Base.TcIO)

## Contents

- [Class Diagram](#class-diagram)
- [Methods](#methods)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class ITF_XTS_Station_Base {
        <<interface>>
        +p_arrMoversNumberOnTheGo : ARRAY [1..Param_XTS.s_nMaxNrOfMovers] OF INT;
        +p_bMoverAtStation : BOOL
        +p_bStaMotionAllowed : BOOL
        +p_bStaStationEnabled : BOOL
        +p_bStaTrackReady : BOOL
        +p_eStationStatus : E_XTS_StationStatus
        +p_fCmdPositionMover : LREAL
        +p_nMoverNr : INT
        +p_nNumberOfMoverOnTheGo : INT
        +p_nStationNr : INT
        +m_AddMoverOnTheWay() BOOL
        +m_AddMoverToStation() BOOL
        +m_ClearMoverFromStation() BOOL
        +m_GetMoversOnTheGo() ARRAY [1..Param_XTS.s_nMaxNrOfMovers] OF ITF_CM_XTS_MoverStation;
    }

    %% Styling
    classDef interfaceClass fill:#e1bee7,stroke:#8e24aa,stroke-width:2px,stroke-dasharray: 5 5
    class ITF_XTS_Station_Base interfaceClass
```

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

## Properties

<details>
<summary><strong>p_arrMoversNumberOnTheGo</strong></summary>

```st
PROPERTY p_arrMoversNumberOnTheGo : ARRAY [1..Param_XTS.s_nMaxNrOfMovers] OF INT;
```

**Access:** Read

</details>

<details>
<summary><strong>p_bMoverAtStation</strong></summary>

```st
PROPERTY p_bMoverAtStation : BOOL
```

**Access:** Read

</details>

<details>
<summary><strong>p_bStaMotionAllowed</strong></summary>

```st
PROPERTY p_bStaMotionAllowed : BOOL
```

**Access:** Read

</details>

<details>
<summary><strong>p_bStaStationEnabled</strong></summary>

```st
PROPERTY p_bStaStationEnabled : BOOL
```

**Access:** Read

</details>

<details>
<summary><strong>p_bStaTrackReady</strong></summary>

```st
PROPERTY p_bStaTrackReady : BOOL
```

**Access:** Read/Write

</details>

<details>
<summary><strong>p_eStationStatus</strong></summary>

```st
PROPERTY p_eStationStatus : E_XTS_StationStatus
```

**Access:** Read

</details>

<details>
<summary><strong>p_fCmdPositionMover</strong></summary>

```st
PROPERTY p_fCmdPositionMover : LREAL
```

**Access:** Read

</details>

<details>
<summary><strong>p_nMoverNr</strong></summary>

```st
PROPERTY p_nMoverNr : INT
```

**Access:** Read

</details>

<details>
<summary><strong>p_nNumberOfMoverOnTheGo</strong></summary>

```st
PROPERTY p_nNumberOfMoverOnTheGo : INT
```

**Access:** Read

</details>

<details>
<summary><strong>p_nStationNr</strong></summary>

```st
PROPERTY p_nStationNr : INT
```

**Access:** Read

</details>

<details>
<summary><strong>p_rstConfig</strong></summary>

```st
PROPERTY p_rstConfig : REFERENCE TO ST_FB_XTS_Station_Base_Config
```

**Access:** Read

</details>

