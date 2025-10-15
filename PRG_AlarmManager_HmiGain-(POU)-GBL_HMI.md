# PRG_AlarmManager_HmiGain (PROGRAM)

[Home](Home) · [POUs](POUs) · [GBL_HMI](GBL_HMI-library)

Source: [GBL_HMI/POUs/1_Management_Layer/AlarmManagement/AlarmManager/PRG_AlarmManager_HmiGain.TcPOU](https://github.com/Gain-Automation-Technology/GBL_HMI/blob/main/GBL_HMI/POUs/1_Management_Layer/AlarmManagement/AlarmManager/PRG_AlarmManager_HmiGain.TcPOU)

## Contents

- [Class Diagram](#class-diagram)
- [Methods](#methods)

## Class Diagram

```mermaid
classDiagram
    class PRG_AlarmManager_HmiGain {
        +m_resetMessage()
        +m_setMessage()
    }
```




## Methods

<details>
<summary><strong>m_resetMessage</strong></summary>

Reset message

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_nWordNo` | `INT` | INPUT |  |
| `i_nBitNo` | `INT` | INPUT |  |

</details>

<details>
<summary><strong>m_setMessage</strong></summary>

Set message

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_nWordNo` | `INT` | INPUT |  |
| `i_nBitNo` | `INT` | INPUT |  |
| `i_nType` | `INT` | INPUT |  |
| `i_sVar1` | `STRING(10)` | INPUT |  |
| `i_sVar2` | `STRING(10)` | INPUT |  |
| `i_sVar3` | `STRING(10)` | INPUT |  |

</details>

