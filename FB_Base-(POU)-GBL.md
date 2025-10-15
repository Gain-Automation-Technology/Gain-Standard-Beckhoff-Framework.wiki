# FB_Base (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/Base/FB_Base.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/Base/FB_Base.TcPOU)

## Contents

- [Class Diagram](#class-diagram)
- [Locals](#locals)
- [Methods](#methods)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class FB_Base {
        +m_Main()
        +p_itfSourceInfo
        +p_sInstancePath
    }

    class ITF_InstancePath {
        <<interface>>
    }

    FB_Base ..|> ITF_InstancePath : implements
```

## Relationships

### Inheritance/Extension

- Extends: —

### Interfaces/Implements

- Implements: `ITF_InstancePath`

## 🔗 Related Components

This component uses the following components:

- `FB_ReadInstanceName`
- `FB_TcSourceInfo`

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_bInitDone` |`BOOL`| `FALSE` | Init is done |
| `s_fbInstancePath` |`FB_ReadInstanceName`| `` | Read the name of the instance |
| `s_fbSourceInfo` |`FB_TcSourceInfo`| `` |  |


## Methods

<details>
<summary><strong>_m_Init</strong></summary>

Initialization, set initial data.

</details>

<details>
<summary><strong>m_Main</strong></summary>

Main method of the FB

</details>

## Properties

<details>
<summary><strong>p_itfSourceInfo</strong></summary>

```st
PROPERTY p_itfSourceInfo
```

</details>

<details>
<summary><strong>p_sInstancePath</strong></summary>

```st
PROPERTY p_sInstancePath : = &#39;call&#39;}
```

</details>

