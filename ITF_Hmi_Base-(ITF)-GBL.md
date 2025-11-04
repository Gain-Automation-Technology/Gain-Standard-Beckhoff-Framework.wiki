
<div style="margin-bottom: 12px;">
	<a href="GBL-library" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

# ITF_Hmi_Base (INTERFACE)

[Home](Home) · [Interfaces](Interfaces) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/HMI/HMI_Base/_DUTs/ITF_Hmi_Base.TcIO](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/HMI/HMI_Base/_DUTs/ITF_Hmi_Base.TcIO)

## Contents

- [Class Diagram](#class-diagram)
- [Methods](#methods)

## Class Diagram

```mermaid
classDiagram
    class ITF_Hmi_Base {
        <<interface>>
        +m_HmiControl()
        +m_HmiUpdateStates()
    }

    %% Styling
    classDef interfaceClass fill:#e1bee7,stroke:#8e24aa,stroke-width:2px,stroke-dasharray: 5 5
    class ITF_Hmi_Base interfaceClass
```

## Methods

<details>
<summary><strong>m_HmiControl</strong></summary>

Process inputs from HMI (e.g., buttons). If applicable, apply limitations and conversion to local variables.

</details>

<details>
<summary><strong>m_HmiUpdateStates</strong></summary>

Write relevant status/data towards HMI.

</details>

