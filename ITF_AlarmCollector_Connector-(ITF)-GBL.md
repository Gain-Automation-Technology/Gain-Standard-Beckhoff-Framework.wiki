# ITF_AlarmCollector_Connector (INTERFACE)

[Home](Home) · [Interfaces](Interfaces) · [GBL](GBL-library)

Source: [GBL/POUs/1_Management_Layer/AlarmManagement/_DUTs/ITF_AlarmCollector_Connector.TcIO](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/1_Management_Layer/AlarmManagement/_DUTs/ITF_AlarmCollector_Connector.TcIO)

## Contents

- [Class Diagram](#class-diagram)
- [Methods](#methods)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class ITF_AlarmCollector_Connector {
        <<interface>>
        +p_bStaDisabled : BOOL
        +m_AddAlarmCollector() BOOL
        +m_AddAlarmHandler() BOOL
        +m_UpdateStateByAlarmHandler() BOOL
        +m_UpdateStateByChildAlarmCollector() BOOL
    }

    %% Styling
    classDef interfaceClass fill:#e1bee7,stroke:#8e24aa,stroke-width:2px,stroke-dasharray: 5 5
    class ITF_AlarmCollector_Connector interfaceClass
```

## Methods

<details>
<summary><strong>m_AddAlarmCollector</strong> → BOOL</summary>

Method to assign a child alarm collector to the list of child alarm collectors at the alarm collector

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_itfAlarmCollector` | `ITF_AlarmCollector` | INPUT |  |

#### Returns
**BOOL**
</details>

<details>
<summary><strong>m_AddAlarmHandler</strong> → BOOL</summary>

Method to assign an alarm handler to the list of alarm handlers at the alarm collector

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_itfAlarmHandler` | `ITF_AlarmHandler` | INPUT |  |

#### Returns
**BOOL**
</details>

<details>
<summary><strong>m_UpdateStateByAlarmHandler</strong> → BOOL</summary>

Method to raise the status alarm active state in the alarm collector by an alarm handler

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_itfAlarmHandler` | `ITF_AlarmHandler` | INPUT |  |

#### Returns
**BOOL**
</details>

<details>
<summary><strong>m_UpdateStateByChildAlarmCollector</strong> → BOOL</summary>

Method to raise the status alarm active state in the alarm collector by an alarm handler

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_itfChildAlarmCollector` | `ITF_AlarmCollector` | INPUT |  |

#### Returns
**BOOL**
</details>

## Properties

<details>
<summary><strong>p_bStaDisabled</strong></summary>

If true, the alarmcollector is disabled.

```st
PROPERTY p_bStaDisabled : BOOL
```

**Access:** Read

</details>

