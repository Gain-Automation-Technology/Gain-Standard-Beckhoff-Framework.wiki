# FB_HMI_Base (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/HMI/HMI_Base/FB_HMI_Base.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/HMI/HMI_Base/FB_HMI_Base.TcPOU)

## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [Locals](#locals)
- [Methods](#methods)

## Class Diagram

```mermaid
classDiagram
    class FB_HMI_Base {
        +i_itfModule: ITF_Hmi_ModuleBase
        +m_HmiControl()
        +m_HmiUpdateStates()
        +m_AddHmi(): BOOL
    }

    class FB_Base {
    }

    FB_HMI_Base --|> FB_Base : extends

    class ITF_Hmi_Base {
        <<interface>>
    }

    FB_HMI_Base ..|> ITF_Hmi_Base : implements
```

## Relationships

### Inheritance/Extension

- Extends: [FB_Base](FB_Base-%28POU%29-GBL)
### Interfaces/Implements

- Implements: `ITF_Hmi_Base`

## 🔗 Related Components

This component uses the following components:

- `ITF_Hmi_ModuleBase`

## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_itfModule` |`ITF_Hmi_ModuleBase`| `` | Interface of the linked CM, EM, unit or other function which has ITF_Hmi_ModuleBase implemented |

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_nIndex` |`UINT`| `` |  |


## Methods

<details>
<summary><strong>m_HmiControl</strong></summary>

Process inputs from HMI (e.g., buttons). If applicable, apply limitations and conversion to local variables.

</details>

<details>
<summary><strong>m_HmiUpdateStates</strong></summary>

Write relevant status/data towards HMI.

</details>

