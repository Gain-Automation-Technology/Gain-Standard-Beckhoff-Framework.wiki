# FB_Light (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/IO/Light/FB_Light.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/IO/Light/FB_Light.TcPOU)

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
    class FB_Light {
        +i_bReqLightOn: BOOL
        +i_bReqFlashLight: BOOL
        +q_bStaLightOn: BOOL
        +m_Main()
        +m_AddHmi(): BOOL
        +p_itfConfig
    }

    class FB_BaseExt {
    }

    FB_Light --|> FB_BaseExt : extends

    class ITF_Light {
        <<interface>>
    }

    FB_Light ..|> ITF_Light : implements
```

## Relationships

### Inheritance/Extension

- Extends: [FB_BaseExt](FB_BaseExt-%28POU%29-GBL)
### Interfaces/Implements

- Implements: `ITF_Light`

## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_bReqLightOn` |`BOOL`| `` | Request light on |
| `i_bReqFlashLight` |`BOOL`| `` | Request light on (flashing) |

## Outputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `q_bStaLightOn` |`BOOL`| `` | Status of the Light in button |

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_itfConfig` |`ITF_Light_Config`| `s_fbConfig` | Configuration struct as an interface |
| `s_fbConfig` |`FB_Light_Config`| `` |  |
| `s_itfStatistics` |`ITF_BaseExt_Statistics`| `s_fbStatistics` | Statistics |
| `s_fbStatistics` |`FB_BaseExt_Statistics`| `` |  |
| `s_bReqPulseLightOn` |`BOOL`| `` | Request Light flashing, this variable is flashing |
| `s_bSetLightOn` |`BOOL`| `` |  |
| `s_fbLight` |`FB_DigitalOutput`| `` | Output Light in pushbutton |
| `s_tonFbLightOn` |`TON`| `` | Timers |
| `s_tonFbLightOff` |`TON`| `` |  |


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
<summary><strong>_m_Outputs</strong></summary>

Set hardware and module outputs.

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

