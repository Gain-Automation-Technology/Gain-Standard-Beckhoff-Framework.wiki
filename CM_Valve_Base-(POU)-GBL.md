# CM_Valve_Base (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Valve/CM_Valve_Base/CM_Valve_Base.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Valve/CM_Valve_Base/CM_Valve_Base.TcPOU)

## Contents

- [Class Diagram](#class-diagram)
- [Locals](#locals)
- [Methods](#methods)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class CM_Valve_Base {
        +m_Off()
        +m_On()
        +m_Release()
        +m_AddHmi(): BOOL
        +p_bStaPosOff
        +p_bStaPosOn
        +p_bStaPosReleased
    }

    class FB_CM_Base {
    }

    CM_Valve_Base --|> FB_CM_Base : extends

    class ITF_CM_Valve_Base {
        <<interface>>
    }

    CM_Valve_Base ..|> ITF_CM_Valve_Base : implements
```

## Relationships

### Inheritance/Extension

- Extends: [FB_CM_Base](FB_CM_Base-%28POU%29-GBL)
### Interfaces/Implements

- Implements: `ITF_CM_Valve_Base`

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_itfConfig_Base` |`ITF_CM_Valve_Base_Config`| `s_fbConfig_Base` | Configuration struct as an interface |
| `s_fbConfig_Base` |`FB_CM_Valve_Base_Config`| `` |  |
| `s_itfStatistics_Base` |`ITF_CM_Valve_Base_Statistics`| `s_fbStatistics_Base` | Statistics |
| `s_fbStatistics_Base` |`FB_CM_Valve_Base_Statistics`| `` |  |
| `s_bStaOn` |`BOOL`| `` | Valve in ON position |
| `s_bStaOff` |`BOOL`| `` | Valve in OFF position |
| `s_bStaReleased` |`BOOL`| `` | Valve in released/unknown position |
| `s_bCmdOn` |`BOOL`| `` | Command to go to ON position |
| `s_bCmdOff` |`BOOL`| `` | Command to go to OFF position |
| `s_bCmdOutput_On` |`BOOL`| `` | Command to set the output to ON state |
| `s_bCmdOutput_Off` |`BOOL`| `` | Command to set the output to OFF state |
| `s_tonBiStableDelayOn` |`TON`| `` | Timer for bi stable output delay ON |
| `s_tonBiStableDelayOff` |`TON`| `` | Timer for bi stable output delay OFF |


## Methods

<details>
<summary><strong>_m_Init</strong></summary>

Module initialization, set initial data.

</details>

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
<summary><strong>_m_Logic</strong></summary>

Handle the internal logic of the control module.

</details>

<details>
<summary><strong>_m_States</strong></summary>

Set statusses of the control module.

</details>

<details>
<summary><strong>_m_Statistics</strong></summary>

Update statistical data.

</details>

<details>
<summary><strong>m_Off</strong></summary>

Switch the valve off. 
Returns TRUE if Valvue is in OFF position

</details>

<details>
<summary><strong>m_On</strong></summary>

Switch the valve on. 
Returns TRUE IF Valvue is in ON position.

</details>

<details>
<summary><strong>m_Release</strong></summary>

Release the valve, the commands s_bCmdOn and s_bCmdOff will both be set to FALSE. 
 Returns TRUE if valve is in released or unknown position

</details>

## Properties

<details>
<summary><strong>p_bStaPosOff</strong></summary>

```st
PROPERTY p_bStaPosOff
```

</details>

<details>
<summary><strong>p_bStaPosOn</strong></summary>

```st
PROPERTY p_bStaPosOn
```

</details>

<details>
<summary><strong>p_bStaPosReleased</strong></summary>

```st
PROPERTY p_bStaPosReleased
```

</details>

