
<div style="margin-bottom: 12px;">
	<a href="GBL-library" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

# ITF_ProgramError (INTERFACE)

[Home](Home) · [Interfaces](Interfaces) · [GBL](GBL-library)

Source: [GBL/POUs/1_Management_Layer/AlarmManagement/ProgramError/_DUTs/ITF_ProgramError.TcIO](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/1_Management_Layer/AlarmManagement/ProgramError/_DUTs/ITF_ProgramError.TcIO)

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
    class ITF_ProgramError interfaceClass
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
<summary><strong>p_stLastErrorData</strong> : <a href="ST_ProgramError-%28DUT%29-GBL">ST_ProgramError</a></summary>

Data of the last program error

```st
PROPERTY p_stLastErrorData : ST_ProgramError
```

**Access:** Read

</details>

