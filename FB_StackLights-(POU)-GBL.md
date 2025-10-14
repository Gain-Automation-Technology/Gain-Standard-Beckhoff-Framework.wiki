# FB_StackLights (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/StackLight/FB_StackLights.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/StackLight/FB_StackLights.TcPOU)

## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [Locals](#locals)
- [Methods](#methods)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class FB_StackLights {
        +i_stConfig: ST_StackLightsWithHorn_Config
        +i_bCmdHornOn_Continuous: BOOL
        +i_bCmdHornOn_Flashing: BOOL
        +i_bCmdRedLightOn_Continuous: BOOL
        +i_bCmdOrangeLightOn_Continuous: BOOL
        +i_bCmdBlueLightOn_Continuous: BOOL
        +i_bCmdGreenLightOn_Continuous: BOOL
        +i_bCmdWhiteLightOn_Continuous: BOOL
        +i_bCmdRedLightOn_Flashing: BOOL
        +i_bCmdOrangeLightOn_Flashing: BOOL
        +i_bCmdBlueLightOn_Flashing: BOOL
        +i_bCmdGreenLightOn_Flashing: BOOL
        +i_bCmdWhiteLightOn_Flashing: BOOL
        +m_Main()
        +m_AddHmi(): BOOL
        +p_rstConfig
    }

    class FB_Base {
    }

    FB_StackLights --|> FB_Base : extends
```

## Relationships

### Inheritance/Extension

- Extends: [FB_Base](FB_Base-%28POU%29-GBL)
### Interfaces/Implements

- Implements: —


## Related Components

This POU uses the following components:- `FB_DigitalOutput`- `ST_StackLightsWithHorn_Config`

## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_stConfig` |[ST_StackLightsWithHorn_Config](ST_StackLightsWithHorn_Config-%28DUT%29-GBL)| `` |  |
| `i_bCmdHornOn_Continuous` |`BOOL`| `` |  |
| `i_bCmdHornOn_Flashing` |`BOOL`| `` |  |
| `i_bCmdRedLightOn_Continuous` |`BOOL`| `` |  |
| `i_bCmdOrangeLightOn_Continuous` |`BOOL`| `` |  |
| `i_bCmdBlueLightOn_Continuous` |`BOOL`| `` |  |
| `i_bCmdGreenLightOn_Continuous` |`BOOL`| `` |  |
| `i_bCmdWhiteLightOn_Continuous` |`BOOL`| `` |  |
| `i_bCmdRedLightOn_Flashing` |`BOOL`| `` |  |
| `i_bCmdOrangeLightOn_Flashing` |`BOOL`| `` |  |
| `i_bCmdBlueLightOn_Flashing` |`BOOL`| `` |  |
| `i_bCmdGreenLightOn_Flashing` |`BOOL`| `` |  |
| `i_bCmdWhiteLightOn_Flashing` |`BOOL`| `` |  |

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_fbDoHorn` |`FB_DigitalOutput`| `` | Horn |
| `s_fbDoStackLight_Red` |`FB_DigitalOutput`| `` | Stacklight; Red light |
| `s_fbDoStackLight_Orange` |`FB_DigitalOutput`| `` | Stacklight; Orange/Yellow/Amber light |
| `s_fbDoStackLight_Blue` |`FB_DigitalOutput`| `` | Stacklight; Blue light |
| `s_fbDoStackLight_Green` |`FB_DigitalOutput`| `` | Stacklight; Green light |
| `s_fbDoStackLight_White` |`FB_DigitalOutput`| `` | Stacklight; White light |


## Methods

<details>
<summary><strong>_m_Logic</strong></summary>

Set stacklight outputs. Stack lights are turned on and off according to PackML
Overwrite this method te create another logic for s_fbDoStartButtonLight and s_fbDoStopButtonLight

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
<summary><strong>p_rstConfig</strong></summary>

```st
PROPERTY p_rstConfig : REFERENCE TO ST_StackLightsWithHorn_Config
```

</details>

