
<div style="margin-bottom: 12px;">
	<a href="../" style="text-decoration:none;">⬅️ Back to GBL_XTS Library</a>
</div>

# ITF_CM_XTS_MoverStation (INTERFACE)

[Home](Home) · [Interfaces](Interfaces) · [GBL_XTS](GBL_XTS-library)

Source: [GBL_XTS/POUs/4_Control_Modules/CM_XTS_Mover/DUTs/ITF_CM_XTS_MoverStation.TcIO](https://github.com/Gain-Automation-Technology/GBL_XTS/blob/main/GBL_XTS/POUs/4_Control_Modules/CM_XTS_Mover/DUTs/ITF_CM_XTS_MoverStation.TcIO)

## Contents

- [Class Diagram](#class-diagram)
- [Methods](#methods)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class ITF_CM_XTS_MoverStation {
        <<interface>>
        +p_bStaTrackReady : BOOL
        +p_eStatus : E_CM_XTS_Mover_Status
        +p_itfServo : ITF_CM_ServoBase
        +p_itfServo_CA_Addon : ITF_CM_Servo_CA_Addon
        +p_nMoverNr : INT
        +m_SetBusyAtStation() BOOL
        +m_SetDoneAtStation() BOOL
        +m_SetNewDestination() BOOL
    }

    %% Styling
    classDef interfaceClass fill:#e1bee7,stroke:#8e24aa,stroke-width:2px,stroke-dasharray: 5 5
    class ITF_CM_XTS_MoverStation interfaceClass
```

## Methods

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
<summary><strong>p_bStaTrackReady</strong></summary>

```st
PROPERTY p_bStaTrackReady : BOOL
```

**Access:** Read/Write

</details>

<details>
<summary><strong>p_eStatus</strong></summary>

```st
PROPERTY p_eStatus : E_CM_XTS_Mover_Status
```

**Access:** Read

</details>

<details>
<summary><strong>p_itfServo</strong></summary>

```st
PROPERTY p_itfServo : ITF_CM_ServoBase
```

**Access:** Read

</details>

<details>
<summary><strong>p_itfServo_CA_Addon</strong></summary>

```st
PROPERTY p_itfServo_CA_Addon : ITF_CM_Servo_CA_Addon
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

