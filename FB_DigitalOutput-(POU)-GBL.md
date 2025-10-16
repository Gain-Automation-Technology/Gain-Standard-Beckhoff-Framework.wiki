# FB_DigitalOutput (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/IO/DigitalOutput/FB_DigitalOutput.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/IO/DigitalOutput/FB_DigitalOutput.TcPOU)

## Contents

- [Class Diagram](#class-diagram)
- [Locals](#locals)
- [Methods](#methods)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class FB_DigitalOutput {
        +m_ForceOff()
        +m_ForceOn()
        +m_Main()
        +m_AddHmi(): BOOL
        +p_bValue
        +p_itfConfig
    }

    class FB_BaseExt {
    }

    FB_DigitalOutput --|> FB_BaseExt : extends

    class ITF_DigitalOutput {
        <<interface>>
    }

    FB_DigitalOutput ..|> ITF_DigitalOutput : implements
```

## Relationships

### Inheritance/Extension

- Extends: [FB_BaseExt](FB_BaseExt-%28POU%29-GBL)
### Interfaces/Implements

- Implements: `ITF_DigitalOutput`

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_itfConfig` |`ITF_DigitalOutput_Config`| `s_fbConfig` | Configuration struct as an interface |
| `s_fbConfig` |`FB_DigitalOutput_Config`| `` |  |
| `s_itfStatistics` |`ITF_BaseExt_Statistics`| `s_fbStatistics` | Statistics |
| `s_fbStatistics` |`FB_BaseExt_Statistics`| `` |  |
| `s_bStaForce_On` |`BOOL`| `` | Forcing |
| `s_bActForce_Value` |`BOOL`| `` |  |
| `s_bReqOutput` |`BOOL`| `` | requested value for output (can be inverted) |


## Methods

<details>
<summary><strong>_m_InitInterfaces</strong> → BOOL;</summary>

Module initialization, set config interface.

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_itfConfig` | `ITF_BaseExt_Config` | INPUT |  |
| `i_itfStatistics` | `ITF_BaseExt_Statistics` | INPUT |  |

#### Returns
**BOOL;**

</details>

<details>
<summary><strong>m_ForceOff</strong></summary>

Turn force value off and reset the force value.
Returns TRUE if forcing is not turned off.

</details>

<details>
<summary><strong>m_ForceOn</strong></summary>

Turn force value on and set the value with i_bValue.
Returns TRUE if forcing is turned on.

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bValue` | `BOOL` | INPUT |  |

</details>

<details>
<summary><strong>m_Main</strong></summary>

Main method of the FB

</details>

## Properties

<details>
<summary><strong>p_bValue</strong></summary>

```st
PROPERTY p_bValue
```

</details>

<details>
<summary><strong>p_itfConfig</strong></summary>

```st
PROPERTY p_itfConfig
```

</details>

