
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

# ITF_CM_ServoAX5000 (INTERFACE)

[Home](Home) · [Interfaces](Interfaces) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/4_Control_Modules/Motion/CM_ServoAX5000/_DUTs/ITF_CM_ServoAX5000.TcIO](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Motion/CM_ServoAX5000/_DUTs/ITF_CM_ServoAX5000.TcIO)

## Contents

- [Class Diagram](#class-diagram)
- [Properties](#properties)
- [Methods](#methods)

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

## Properties

| Name | Type | Description |
| ---- | ---- | ----------- |
| `p_itfConfig` | [ITF_CM_ServoAX5000_Config](GSBF_Common/POUs/4_Control_Modules/Motion/CM_ServoAX5000/_Config/ITF_CM_ServoAX5000_Config) | Gets the interface to the configuration |
| `p_itfStatistics` | [ITF_CM_Base_Statistics](GSBF_Common/POUs/4_Control_Modules/Base/_Statistics/ITF_CM_Base_Statistics) | Gets the interface to the Statistics |
## Methods

<details>
<summary><strong>m_BrakeLock</strong></summary>

Locks the brake of the servo.

</details>

<details>
<summary><strong>m_BrakeUnLock</strong></summary>

Unlocks the brake of the servo.

</details>

