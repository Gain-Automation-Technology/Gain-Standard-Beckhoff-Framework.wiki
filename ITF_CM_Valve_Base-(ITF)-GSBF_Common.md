[Home](Home) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/4_Control_Modules/Valve/CM_Valve_Base/_DUTs/ITF_CM_Valve_Base.TcIO](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/v1.5.0.0/GSBF_Common/POUs/4_Control_Modules/Valve/CM_Valve_Base/_DUTs/ITF_CM_Valve_Base.TcIO)


# ITF_CM_Valve_Base (ITF)

## Contents

- [Class Diagram](#class-diagram)
- [Properties](#properties)
- [Methods](#methods)

## Class Diagram

```mermaid
classDiagram
    class ITF_CM_Valve_Base {
        <<interface>>
        +p_bStaPosOff : BOOL
        +p_bStaPosOn : BOOL
        +p_bStaPosReleased : BOOL
        +m_Off() BOOL
        +m_On() BOOL
        +m_Release() BOOL
    }

    %% Styling
    classDef interfaceClass fill:#e1bee7,stroke:#8e24aa,stroke-width:2px,stroke-dasharray: 5 5
    class ITF_CM_Valve_Base:::interfaceClass
```

## Properties

| Name | Type | Description |
| ---- | ---- | ----------- |
| `p_bStaPosOff` | `BOOL` | Get the status of the valve when in OFF position. Returns TRUE when valve in OFF position, return FALSE when valve is not in OFF Position |
| `p_bStaPosOn` | `BOOL` | Get the status of the valve when in ON position. Returns TRUE when valve in ON position, return FALSE when valve is not in ON Position |
| `p_bStaPosReleased` | `BOOL` | Get the status of the valve when released. Returns TRUE when valve is released, return FALSE when valve is not released |
## Methods

<details>
<summary><strong>m_Off</strong> → BOOL</summary>

Switch the valve off. 
Returns TRUE if Valvue is in OFF position

#### Returns
**BOOL** - Switch the valve off. 
Returns TRUE if Valvue is in OFF position
</details>

<details>
<summary><strong>m_On</strong> → BOOL</summary>

Switch the valve on. 
Returns TRUE if Valvue is in ON position

#### Returns
**BOOL** - Switch the valve on. 
Returns TRUE if Valvue is in ON position
</details>

<details>
<summary><strong>m_Release</strong> → BOOL</summary>

Release the valve, the commands s_bCmdOn and s_bCmdOff will both be set to FALSE. 
Returns TRUE if valve is in released or unknown position

#### Returns
**BOOL** - Release the valve, the commands s_bCmdOn and s_bCmdOff will both be set to FALSE. 
Returns TRUE if valve is in released or unknown position
</details>

