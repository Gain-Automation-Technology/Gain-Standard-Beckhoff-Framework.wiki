# FB_PushButtonLight (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/IO/PushButtonLight/FB_PushButtonLight.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/IO/PushButtonLight/FB_PushButtonLight.TcPOU)

## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [Outputs](#outputs)
- [Locals](#locals)
- [Methods](#methods)

## Class Diagram

```mermaid
classDiagram
    class FB_PushButtonLight {
        +i_bReqLightOn: BOOL
        +i_bReqFlashLight: BOOL
        +i_stConfig: ST_PushButtonLight_Config
        +q_bStaInput: BOOL
        +q_bStaInputRaw: BOOL
        +q_bStaInputOsr: BOOL
        +q_bStaInputOsf: BOOL
        +q_bStaInputRawOsr: BOOL
        +q_bStaInputRawOsf: BOOL
        +m_Main()
        +m_AddHmi(): BOOL
    }

    class FB_Base {
    }

    FB_PushButtonLight --|> FB_Base : extends
```

## Relationships

### Inheritance/Extension

- Extends: [FB_Base](FB_Base-%28POU%29-GBL)
### Interfaces/Implements

- Implements: —


## Related Components

This POU uses the following components:- `FB_DigitalInput`- `FB_Light`- `ST_PushButtonLight_Config`

## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_bReqLightOn` |`BOOL`| `` | Request light on |
| `i_bReqFlashLight` |`BOOL`| `` | Request to flash light |
| `i_stConfig` |[ST_PushButtonLight_Config](ST_PushButtonLight_Config-%28DUT%29-GBL)| `` | Config Interface |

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
| `s_fbPushButton` |`FB_DigitalInput`| `` | Input Pushbutton |
| `s_fbLight` |`FB_Light`| `` | Output light |


## Methods

<details>
<summary><strong>_m_Inputs</strong></summary>

Read hardware and module inputs. If applicable, apply filtering, scaling and/or conversion to local variables.

</details>

<details>
<summary><strong>m_Main</strong></summary>

Main method of the FB

</details>

