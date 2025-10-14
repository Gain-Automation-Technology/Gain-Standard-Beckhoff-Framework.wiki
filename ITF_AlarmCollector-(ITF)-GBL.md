# ITF_AlarmCollector (INTERFACE)

[Home](Home) · [Interfaces](Interfaces) · [GBL](GBL-library)

Source: [GBL/POUs/1_Management_Layer/AlarmManagement/AlarmCollector/_DUTs/ITF_AlarmCollector.TcIO](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/1_Management_Layer/AlarmManagement/AlarmCollector/_DUTs/ITF_AlarmCollector.TcIO)

## Contents

- [Class Diagram](#class-diagram)
- [Methods](#methods)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class ITF_AlarmCollector {
        <<interface>>
        +p_itfAlarmHandlers : REFERENCE TO ARRAY[1..c_nMaxHandlersPerCollector] OF ITF_AlarmHandler
        +p_nStaNrOfAlarmHandlers : UINT
        +p_rstConfig : REFERENCE TO ST_AlarmCollector_Config
        +p_stStaAlarmCollectedState : ST_AlarmCollectedState
        +m_CmdReset()
    }

    %% Styling
    classDef interfaceClass fill:#e1bee7,stroke:#8e24aa,stroke-width:2px,stroke-dasharray: 5 5
    class ITF_AlarmCollector interfaceClass
```

## Methods

<details>
<summary><strong>m_CmdReset</strong></summary>

Methode to reset the alarm

</details>

## Properties

<details>
<summary><strong>p_itfAlarmHandlers</strong></summary>

Reference to list of interfaces of alarm handlers

```st
PROPERTY p_itfAlarmHandlers : REFERENCE TO ARRAY[1..c_nMaxHandlersPerCollector] OF ITF_AlarmHandler
```

**Access:** Read

</details>

<details>
<summary><strong>p_nStaNrOfAlarmHandlers</strong></summary>

Actual number of assigned alarm handlers to the list of alarm handlers

```st
PROPERTY p_nStaNrOfAlarmHandlers : UINT
```

**Access:** Read

</details>

<details>
<summary><strong>p_rstConfig</strong></summary>

Get i_stConfig

```st
PROPERTY p_rstConfig : REFERENCE TO ST_AlarmCollector_Config
```

**Access:** Read

</details>

<details>
<summary><strong>p_stStaAlarmCollectedState</strong></summary>

Actual action statusses of the alarm collector

```st
PROPERTY p_stStaAlarmCollectedState : ST_AlarmCollectedState
```

**Access:** Read

</details>

