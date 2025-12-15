
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

# ITF_ProgramError (INTERFACE)

[Home](Home) · [Interfaces](Interfaces) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/1_Management_Layer/AlarmManagement/ProgramError/_DUTs/ITF_ProgramError.TcIO](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/1_Management_Layer/AlarmManagement/ProgramError/_DUTs/ITF_ProgramError.TcIO)

## Contents

- [Class Diagram](#class-diagram)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class ITF_ProgramError {
        <<interface>>
        +p_bStaError : BOOL
        +p_stLastErrorData : ST_ProgramError
    }

    %% Styling
    classDef interfaceClass fill:#e1bee7,stroke:#8e24aa,stroke-width:2px,stroke-dasharray: 5 5
    class ITF_ProgramError:::interfaceClass
```

## Properties

<details>
<summary><strong>p_bStaError</strong> : BOOL</summary>

If true, the alarm is active.

```st
PROPERTY p_bStaError : BOOL
```

**Access:** Read

</details>

<details>
<summary><strong>p_stLastErrorData</strong> : <a href="ST_ProgramError-%28DUT%29-GSBF_Common">ST_ProgramError</a></summary>

Data of the last program error

```st
PROPERTY p_stLastErrorData : ST_ProgramError
```

**Access:** Read

</details>

