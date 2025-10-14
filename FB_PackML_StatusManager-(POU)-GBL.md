# FB_PackML_StatusManager (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/1_Management_Layer/PackMLManagement/PackMLStatusManager/FB_PackML_StatusManager.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/1_Management_Layer/PackMLManagement/PackMLStatusManager/FB_PackML_StatusManager.TcPOU)

## Contents

- [Class Diagram](#class-diagram)
- [Outputs](#outputs)
- [Locals](#locals)
- [Methods](#methods)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class FB_PackML_StatusManager {
        +q_astPackML_status: ARRAY[1..Param_packML.c_nMaxNrOfChildren] OF ST_PackML_Status
        +m_AddChild() BOOL
        +m_Main()
        +m_AddHmi(): BOOL
        +p_bStaEnabled
        +p_itfStatusManager
    }

    class FB_Base {
    }

    FB_PackML_StatusManager --|> FB_Base : extends

    class ITF_PackML_StatusManager {
        <<interface>>
    }

    FB_PackML_StatusManager ..|> ITF_PackML_StatusManager : implements
```

## Relationships

### Inheritance/Extension

- Extends: [FB_Base](FB_Base-%28POU%29-GBL)
### Interfaces/Implements

- Implements: `ITF_PackML_StatusManager`# !

## Outputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `q_astPackML_status` |`ARRAY[1..Param_packML.c_nMaxNrOfChildren] OF ST_PackML_Status`| `` | Array with PackML statusses per FB_PackML |

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_aitfPackMLinterface_List` |`ARRAY[1..Param_packML.c_nMaxNrOfChildren] OF ITF_PackML_Child`| `` |  |


## Methods

<details>
<summary><strong>m_AddChild</strong> → BOOL</summary>

Add child

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_itfChild` | `ITF_PackML_Child` | INPUT |  |

#### Returns
**BOOL**

</details>

<details>
<summary><strong>m_Main</strong></summary>

Main method of the FB

</details>

## Properties

<details>
<summary><strong>p_bStaEnabled</strong></summary>

```st
PROPERTY p_bStaEnabled : = &#39;call&#39;}
```

</details>

<details>
<summary><strong>p_itfStatusManager</strong></summary>

```st
PROPERTY p_itfStatusManager : ITF_PackML_StatusManager
```

</details>

