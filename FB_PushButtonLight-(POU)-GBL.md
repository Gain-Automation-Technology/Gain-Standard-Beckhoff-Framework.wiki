# FB_PushButtonLight (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/IO/PushButtonLight/FB_PushButtonLight.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/IO/PushButtonLight/FB_PushButtonLight.TcPOU)

## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [Outputs](#outputs)
- [Locals](#locals)
- [Methods](#methods)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class FB_PushButtonLight {
        +i_bReqLightOn: BOOL
        +i_bReqFlashLight: BOOL
        +q_bStaInput: BOOL
        +q_bStaInputRaw: BOOL
        +q_bStaInputOsr: BOOL
        +q_bStaInputOsf: BOOL
        +q_bStaInputRawOsr: BOOL
        +q_bStaInputRawOsf: BOOL
        +m_Main()
        +m_AddHmi(): BOOL
        +p_itfConfig
    }

    class FB_BaseExt {
    }

    FB_PushButtonLight --|> FB_BaseExt : extends

    class ITF_PushButtonLight {
        <<interface>>
    }

    FB_PushButtonLight ..|> ITF_PushButtonLight : implements
```

## Relationships

### Inheritance/Extension

- Extends: [FB_BaseExt](FB_BaseExt-%28POU%29-GBL)
### Interfaces/Implements

- Implements: `ITF_PushButtonLight`

## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_bReqLightOn` |`BOOL`| `` | Request light on |
| `i_bReqFlashLight` |`BOOL`| `` | Request to flash light |

## Outputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `q_bStaInput` |`BOOL`| `` | Filtered value input (can be inverted) |
| `q_bStaInputRaw` |`BOOL`| `` | Raw value input (can be inverted), without filtering |
| `q_bStaInputOsr` |`BOOL`| `` | one shot rising edge value input |
| `q_bStaInputOsf` |`BOOL`| `` | one shot falling edge value input |
| `q_bStaInputRawOsr` |`BOOL`| `` | one shot rising edge raw value input, without filtering |
| `q_bStaInputRawOsf` |`BOOL`| `` | one shot falling edge raw value input, without filtering |

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_itfConfig` |`ITF_PushButtonLight_Config`| `s_fbConfig` | Configuration struct as an interface |
| `s_fbConfig` |`FB_PushButtonLight_Config`| `` |  |
| `s_itfStatistics` |`ITF_CM_Base_Statistics`| `s_fbStatistics` | Statistics |
| `s_fbStatistics` |`FB_CM_Base_Statistics`| `` |  |
| `s_fbPushButton` |`FB_DigitalInput`| `` | Input Pushbutton |
| `s_fbLight` |`FB_Light`| `` | Output light |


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
<summary><strong>_m_Inputs</strong></summary>

Read hardware and module inputs. If applicable, apply filtering, scaling and/or conversion to local variables.

</details>

<details>
<summary><strong>m_Main</strong></summary>

Main method of the FB

</details>

## Properties

<details>
<summary><strong>p_itfConfig</strong></summary>

```st
PROPERTY p_itfConfig
```

</details>

