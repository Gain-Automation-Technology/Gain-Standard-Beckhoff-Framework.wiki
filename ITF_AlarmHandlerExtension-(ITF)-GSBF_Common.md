
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

# ITF_AlarmHandlerExtension (INTERFACE)

[Home](Home) · [Interfaces](Interfaces) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/1_Management_Layer/AlarmManagement/AlarmHandler/_DUTs/ITF_AlarmHandlerExtension.TcIO](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/1_Management_Layer/AlarmManagement/AlarmHandler/_DUTs/ITF_AlarmHandlerExtension.TcIO)

## Contents

- [Class Diagram](#class-diagram)
- [Methods](#methods)

## Class Diagram

```mermaid
classDiagram
    class ITF_AlarmHandlerExtension {
        <<interface>>
        +m_EventClear()
        +m_EventRaise()
        +m_StateCleared()
        +m_StateRaised()
    }

    %% Styling
    classDef interfaceClass fill:#e1bee7,stroke:#8e24aa,stroke-width:2px,stroke-dasharray: 5 5
    class ITF_AlarmHandlerExtension:::interfaceClass
```

## Methods

<details>
<summary><strong>m_EventClear</strong></summary>

Methode to reset the alarm

</details>

<details>
<summary><strong>m_EventRaise</strong></summary>

Methode to set the alarm with optional message texts, with adjustable delay time

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_sMessage` | `STRING(Param_Alarms.c_nMaxMessageLength)` | INPUT | Aditional alarm variable/text |

</details>

<details>
<summary><strong>m_StateCleared</strong></summary>

Methode to reset the alarm

</details>

<details>
<summary><strong>m_StateRaised</strong></summary>

Methode to reset the alarm

</details>

