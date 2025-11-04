
<div style="margin-bottom: 12px;">
	<a href="GBL-library" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

# ITF_CM_ServoAX5000 (INTERFACE)

[Home](Home) · [Interfaces](Interfaces) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Motion/CM_ServoAX5000/_DUTs/ITF_CM_ServoAX5000.TcIO](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Motion/CM_ServoAX5000/_DUTs/ITF_CM_ServoAX5000.TcIO)

## Contents

- [Class Diagram](#class-diagram)
- [Methods](#methods)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class ITF_CM_ServoAX5000 {
        <<interface>>
        +p_itfConfig : ITF_CM_ServoAX5000_Config
        +p_itfStatistics : ITF_CM_Base_Statistics
        +m_BrakeLock()
        +m_BrakeUnLock()
        +m_Home() BOOL
    }

    %% Styling
    classDef interfaceClass fill:#e1bee7,stroke:#8e24aa,stroke-width:2px,stroke-dasharray: 5 5
    class ITF_CM_ServoAX5000 interfaceClass
```

## Methods

<details>
<summary><strong>m_BrakeLock</strong></summary>

Locks the brake of the servo.

</details>

<details>
<summary><strong>m_BrakeUnLock</strong></summary>

Unlocks the brake of the servo.

</details>

<details>
<summary><strong>m_Home</strong> → BOOL</summary>

Home

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdExecute` | `BOOL` | INPUT | Re-start sequencer, one cycle high |
| `i_bForceReference` | `BOOL` | INPUT | Do allways a reference also when the axis is already referenced |
| `i_eHomingMode` | `MC_HomingMode` | INPUT | Determines how the calibration is performed. |
| `i_eBufferMode` | `MC_BufferMode` | INPUT | Buffer Mode, currently not implemented |
| `i_fPosition` | `LREAL` | INPUT | New position |
| `i_stOptions` | `ST_HomingOptions` | INPUT | Data structure containing additional, rarely used parameters. The input can normally remain open. |

#### Returns
**BOOL**
</details>

## Properties

<details>
<summary><strong>p_itfConfig</strong> : <a href="ITF_CM_ServoAX5000_Config-%28ITF%29-GBL">ITF_CM_ServoAX5000_Config</a></summary>

Gets the interface to the configuration

```st
PROPERTY p_itfConfig : ITF_CM_ServoAX5000_Config
```

**Access:** Read

</details>

<details>
<summary><strong>p_itfStatistics</strong> : <a href="ITF_CM_Base_Statistics-%28ITF%29-GBL">ITF_CM_Base_Statistics</a></summary>

Gets the interface to the Statistics

```st
PROPERTY p_itfStatistics : ITF_CM_Base_Statistics
```

**Access:** Read

</details>

