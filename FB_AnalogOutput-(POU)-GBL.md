# FB_AnalogOutput (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/IO/AnalogOutput/FB_AnalogOutput.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/IO/AnalogOutput/FB_AnalogOutput.TcPOU)

## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [Locals](#locals)
- [Methods](#methods)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class FB_AnalogOutput {
        +i_stConfig: ST_AnalogOutput_Config
        +i_fValue: LREAL
        +m_ForceOff()
        +m_ForceOn()
        +m_Main()
        +m_SimulationOff()
        +m_SimulationOn()
        +m_AddHmi(): BOOL
        +p_fStaValue
        +p_fStaValueRaw
        +p_rstConfig
    }

    class FB_Base {
    }

    FB_AnalogOutput --|> FB_Base : extends

    class ITF_IO_AnalogOutput {
        <<interface>>
    }

    FB_AnalogOutput ..|> ITF_IO_AnalogOutput : implements
```

## Relationships

### Inheritance/Extension

- Extends: [FB_Base](FB_Base-%28POU%29-GBL)
### Interfaces/Implements

- Implements: `ITF_IO_AnalogOutput`

## Related Components

This POU uses the following components:- `FB_Scale`- `ST_AnalogOutput_Config`

## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_stConfig` |[ST_AnalogOutput_Config](ST_AnalogOutput_Config-%28DUT%29-GBL)| `` | Config Interface |
| `i_fValue` |`LREAL`| `` | Output data value in engineering units |

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_fValue` |`LREAL`| `` | Output data value in engineering units |
| `s_fbScaleOutput` |`FB_Scale`| `` | FB for scaling Output |
| `s_bStaForce_On` |`BOOL`| `` | Forcing |
| `s_fActForce_Value` |`LREAL`| `` |  |
| `s_bStaSimulation_On` |`BOOL`| `` | Simulation |


## Methods

<details>
<summary><strong>m_ForceOff</strong></summary>

Turn force value off and reset the force value.
Returns TRUE if forcing is not turned off.

</details>

<details>
<summary><strong>m_ForceOn</strong></summary>

Turn force value on and set the value with i_fValue.
Returns TRUE if forcing is turned on.

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_fValue` | `LREAL` | INPUT |  |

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
<summary><strong>p_fStaValue</strong></summary>

```st
PROPERTY p_fStaValue
```

</details>

<details>
<summary><strong>p_fStaValueRaw</strong></summary>

```st
PROPERTY p_fStaValueRaw
```

</details>

<details>
<summary><strong>p_rstConfig</strong></summary>

```st
PROPERTY p_rstConfig
```

</details>

