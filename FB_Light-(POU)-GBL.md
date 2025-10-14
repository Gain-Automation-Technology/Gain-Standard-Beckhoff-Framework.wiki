# FB_Light (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/IO/Light/FB_Light.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/IO/Light/FB_Light.TcPOU)

## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [Outputs](#outputs)
- [Locals](#locals)
- [Methods](#methods)

## Class Diagram

```mermaid
classDiagram
    class FB_Light {
        +i_bReqLightOn: BOOL
        +i_bReqFlashLight: BOOL
        +i_stConfig: ST_Light_Config
        +q_bStaLightOn: BOOL
        +m_Main()
        +m_AddHmi(): BOOL
    }

    class FB_Base {
    }

    FB_Light --|> FB_Base : extends
```

## Relationships

### Inheritance/Extension

- Extends: [FB_Base](FB_Base-%28POU%29-GBL)
### Interfaces/Implements

- Implements: —


## Related Components

This POU uses the following components:- `FB_DigitalOutput`- `ST_Light_Config`

## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_bReqLightOn` |`BOOL`| `` | Request light on |
| `i_bReqFlashLight` |`BOOL`| `` | Request light on (flashing) |
| `i_stConfig` |[ST_Light_Config](ST_Light_Config-%28DUT%29-GBL)| `` | Config Interface |

## Outputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `q_bStaLightOn` |`BOOL`| `` | status of the Light in button |

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_bReqPulseLightOn` |`BOOL`| `` | Request Light flashing, this variable is flashing |
| `s_bSetLightOn` |`BOOL`| `` |  |
| `s_fbLight` |`FB_DigitalOutput`| `` | Output Light in pushbutton |
| `s_tonFbLightOn` |`TON`| `` | Timer |
| `s_tonFbLightOff` |`TON`| `` |  |


## Methods

<details>
<summary><strong>_m_Outputs</strong></summary>

Set hardware and module outputs.

</details>

<details>
<summary><strong>m_Main</strong></summary>

Main method of the FB

</details>

