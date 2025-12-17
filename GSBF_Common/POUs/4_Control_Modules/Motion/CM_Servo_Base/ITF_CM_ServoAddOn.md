
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

# ITF_CM_ServoAddOn (INTERFACE)

[Home](Home) · [Interfaces](Interfaces) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/4_Control_Modules/Motion/CM_Servo_Base/_DUTs/ITF_CM_ServoAddOn.TcIO](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Motion/CM_Servo_Base/_DUTs/ITF_CM_ServoAddOn.TcIO)

## Contents

- [Class Diagram](#class-diagram)
- [Properties](#properties)
- [Methods](#methods)

## Class Diagram

```mermaid
classDiagram
    class ITF_CM_ServoAddOn {
        <<interface>>
        +p_itfAxis : ITF_CM_Encoder_Base
        +m_Main()
    }

    %% Styling
    classDef interfaceClass fill:#e1bee7,stroke:#8e24aa,stroke-width:2px,stroke-dasharray: 5 5
    class ITF_CM_ServoAddOn:::interfaceClass
```

## Properties

| Name | Type | Description |
| ---- | ---- | ----------- |
| `p_itfAxis` | [ITF_CM_Encoder_Base](GSBF_Common/POUs/4_Control_Modules/Motion/CM_Encoder_Base/_DUTs/ITF_CM_Encoder_Base) |  |
## Methods

<details>
<summary><strong>m_Main</strong></summary>

Auto-generated description for Main.

</details>

