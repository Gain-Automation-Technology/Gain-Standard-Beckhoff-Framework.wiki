# FB_DigitalOutput (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/IO/DigitalOutput/FB_DigitalOutput.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/IO/DigitalOutput/FB_DigitalOutput.TcPOU)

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
    class FB_DigitalOutput {
        +i_stConfig: ST_DigitalOutput_Config
        +i_bReqOutput: BOOL
        +q_bStaOutput: BOOL
        +m_ForceOff()
        +m_ForceOn()
        +m_Main()
        +m_SimulationOff()
        +m_SimulationOn()
        +m_AddHmi(): BOOL
        +p_bStaValue
        +p_rstConfig
    }

    class FB_Base {
    }

    FB_DigitalOutput --|> FB_Base : extends

    class ITF_IO_DigitalOutput {
        <<interface>>
    }

    FB_DigitalOutput ..|> ITF_IO_DigitalOutput : implements
```

## Relationships

### Inheritance/Extension

- Extends: [FB_Base](FB_Base-%28POU%29-GBL)
### Interfaces/Implements

- Implements: `ITF_IO_DigitalOutput`

## Related Components

This POU uses the following components:- `ST_DigitalOutput_Config`

## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_stConfig` |[ST_DigitalOutput_Config](ST_DigitalOutput_Config-%28DUT%29-GBL)| `` | Config Interface |
| `i_bReqOutput` |`BOOL`| `` | requested value for output (can be inverted) |

## Outputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `q_bStaOutput` |`BOOL`| `` |  |

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_bReqOutput` |`BOOL`| `` | requested value for output (can be inverted) |
| `s_bStaForce_On` |`BOOL`| `` | Forcing |
| `s_bActForce_Value` |`BOOL`| `` |  |
| `s_bStaSimulation_On` |`BOOL`| `` | Simulation |


## Methods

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

<details>
<summary><strong>m_SimulationOff</strong></summary>

Method to turn the simulation off.
Returns TRUE if simulation is turned OFF.

</details>

<details>
<summary><strong>m_SimulationOn</strong></summary>

Method to turn the simulation on and forces hardware output to FALSE, while the output status is functioning as if the hardware output is NOT forced to false.
Returns TRUE if simulation is turned ON.

</details>

## Properties

<details>
<summary><strong>p_bStaValue</strong></summary>

```st
PROPERTY p_bStaValue
```

</details>

<details>
<summary><strong>p_rstConfig</strong></summary>

```st
PROPERTY p_rstConfig
```

</details>

