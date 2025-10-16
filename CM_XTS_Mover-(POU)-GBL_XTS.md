# CM_XTS_Mover (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL_XTS](GBL_XTS-library)

Source: [GBL_XTS/POUs/4_Control_Modules/CM_XTS_Mover/CM_XTS_Mover.TcPOU](https://github.com/Gain-Automation-Technology/GBL_XTS/blob/main/GBL_XTS/POUs/4_Control_Modules/CM_XTS_Mover/CM_XTS_Mover.TcPOU)

## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [Locals](#locals)
- [Methods](#methods)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class CM_XTS_Mover {
        +i_nMoverNr: INT
        +i_itfTransportManager: ITF_XTS_Manager
        +m_ClearStationFromMover() BOOL
        +m_SetArrivedAtStation() BOOL
        +m_SetBusyAtStation() BOOL
        +m_SetDoneAtStation() BOOL
        +m_SetNewDestination() BOOL
        +m_AddHmi(): BOOL
        +p_bStaAtStation
        +p_bStaHasJob
        +p_bStaTrackReady
    }

    class CM_Servo_CaAddon {
    }

    CM_XTS_Mover --|> CM_Servo_CaAddon : extends

    class ITF_CM_XTS_Mover {
        <<interface>>
    }

    CM_XTS_Mover ..|> ITF_CM_XTS_Mover : implements

    class ITF_CM_XTS_MoverStation {
        <<interface>>
    }

    CM_XTS_Mover ..|> ITF_CM_XTS_MoverStation : implements
```

## Relationships

### Inheritance/Extension

- Extends: [CM_Servo_CaAddon](CM_Servo_CaAddon-%28POU%29-GBL_XTS)
### Interfaces/Implements

- Implements: `ITF_CM_XTS_Mover`, `ITF_CM_XTS_MoverStation`

## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_nMoverNr` |`INT`| `` |  |
| `i_itfTransportManager` |`ITF_XTS_Manager`| `` |  |

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_nDestination` |`INT`| `` |  |
| `s_nActiveStation` |`INT`| `` |  |
| `s_bStaAtStation` |`BOOL`| `` |  |
| `s_eStationStatus` |[E_CM_XTS_Mover_Status](E_CM_XTS_Mover_Status-%28DUT%29-GBL_XTS)| `` |  |
| `s_bStaHasJob` |`BOOL`| `` |  |
| `s_bStaTrackReady` |`BOOL`| `` |  |


## Methods

<details>
<summary><strong>_m_Init</strong></summary>

Initialization, set initial data.

</details>

<details>
<summary><strong>m_ClearStationFromMover</strong> → BOOL</summary>

Reset station from mover

#### Returns
**BOOL**

</details>

<details>
<summary><strong>m_SetArrivedAtStation</strong> → BOOL</summary>

Set arrived at station

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_nStationNumber` | `INT` | INPUT |  |

#### Returns
**BOOL**

</details>

<details>
<summary><strong>m_SetBusyAtStation</strong> → BOOL</summary>

Set busy at station

#### Returns
**BOOL**

</details>

<details>
<summary><strong>m_SetDoneAtStation</strong> → BOOL</summary>

Set done at station

#### Returns
**BOOL**

</details>

<details>
<summary><strong>m_SetNewDestination</strong> → BOOL</summary>

Set new destination

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_nNextDestination` | `INT` | INPUT |  |

#### Returns
**BOOL**

</details>

## Properties

<details>
<summary><strong>p_bStaAtStation</strong></summary>

```st
PROPERTY p_bStaAtStation : = &#39;call&#39;}
```

</details>

<details>
<summary><strong>p_bStaHasJob</strong></summary>

```st
PROPERTY p_bStaHasJob : = &#39;call&#39;}
```

</details>

<details>
<summary><strong>p_bStaTrackReady</strong></summary>

```st
PROPERTY p_bStaTrackReady : = &#39;call&#39;}
```

</details>

<details>
<summary><strong>p_eStatus</strong></summary>

```st
PROPERTY p_eStatus : = &#39;call&#39;}
```

</details>

<details>
<summary><strong>p_itfMoverStation</strong></summary>

```st
PROPERTY p_itfMoverStation : ITF_CM_XTS_MoverStation
```

</details>

<details>
<summary><strong>p_itfServo</strong></summary>

```st
PROPERTY p_itfServo : ITF_CM_ServoBase
```

</details>

<details>
<summary><strong>p_itfServo_CA_Addon</strong></summary>

```st
PROPERTY p_itfServo_CA_Addon : ITF_CM_Servo_CA_Addon
```

</details>

<details>
<summary><strong>p_nActiveStation</strong></summary>

```st
PROPERTY p_nActiveStation : = &#39;call&#39;}
```

</details>

<details>
<summary><strong>p_nMoverNr</strong></summary>

```st
PROPERTY p_nMoverNr : = &#39;call&#39;}
```

</details>

<details>
<summary><strong>p_nNextDestination</strong></summary>

```st
PROPERTY p_nNextDestination : = &#39;call&#39;}
```

</details>

