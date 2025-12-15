
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

# ITF_CM_ServoAX5000 (INTERFACE)

[Home](Home) · [Interfaces](Interfaces) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/4_Control_Modules/Motion/CM_ServoAX5000/_DUTs/ITF_CM_ServoAX5000.TcIO](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Motion/CM_ServoAX5000/_DUTs/ITF_CM_ServoAX5000.TcIO)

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
    }

    %% Styling
    classDef interfaceClass fill:#e1bee7,stroke:#8e24aa,stroke-width:2px,stroke-dasharray: 5 5
    class ITF_CM_ServoAX5000:::interfaceClass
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

## Properties

<details>
<summary><strong>p_itfConfig</strong> : <a href="ITF_CM_ServoAX5000_Config-%28ITF%29-GSBF_Common">ITF_CM_ServoAX5000_Config</a></summary>

Gets the interface to the configuration

```st
PROPERTY p_itfConfig : ITF_CM_ServoAX5000_Config
```

**Access:** Read

</details>

<details>
<summary><strong>p_itfStatistics</strong> : <a href="ITF_CM_Base_Statistics-%28ITF%29-GSBF_Common">ITF_CM_Base_Statistics</a></summary>

Gets the interface to the Statistics

```st
PROPERTY p_itfStatistics : ITF_CM_Base_Statistics
```

**Access:** Read

</details>

