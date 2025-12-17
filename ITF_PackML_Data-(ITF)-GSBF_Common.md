
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

# ITF_PackML_Data (INTERFACE)

[Home](Home) · [Interfaces](Interfaces) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/PackML/_DUTs/ITF_PackML_Data.TcIO](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/PackML/_DUTs/ITF_PackML_Data.TcIO)

## Contents

- [Class Diagram](#class-diagram)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class ITF_PackML_Data {
        <<interface>>
        +p_bAlwStateChange : BOOL
        +p_bCfgEnable : BOOL
        +p_bStateComplete : BOOL
        +p_bStateEntry : BOOL
        +p_bSubStateEntry : BOOL
        +p_eActCntrlCmd : E_PackML_CntrlCmd
        +p_eActMode : E_PackML_Mode
        +p_eActReqMode : E_PackML_Mode
        +p_eActReqState : E_PackML_State
        +p_eActState : E_PackML_State
        +p_eReqMode : E_PackML_Mode
        +p_nActReqSubState : INT
        +p_nActSubState : INT
        +p_tmStateTime : TIME
    }

    %% Styling
    classDef interfaceClass fill:#e1bee7,stroke:#8e24aa,stroke-width:2px,stroke-dasharray: 5 5
    class ITF_PackML_Data:::interfaceClass
```

## Properties

| Name | Type | Description |
| ---- | ---- | ----------- |
| `p_bAlwStateChange` | `BOOL` |  |
| `p_bCfgEnable` | `BOOL` |  |
| `p_bStateComplete` | `BOOL` |  |
| `p_bStateEntry` | `BOOL` |  |
| `p_bSubStateEntry` | `BOOL` |  |
| `p_eActCntrlCmd` | [E_PackML_CntrlCmd](E_PackML_CntrlCmd-%28DUT%29-GSBF_Common) |  |
| `p_eActMode` | [E_PackML_Mode](E_PackML_Mode-%28DUT%29-GSBF_Common) |  |
| `p_eActReqMode` | [E_PackML_Mode](E_PackML_Mode-%28DUT%29-GSBF_Common) |  |
| `p_eActReqState` | [E_PackML_State](E_PackML_State-%28DUT%29-GSBF_Common) |  |
| `p_eActState` | [E_PackML_State](E_PackML_State-%28DUT%29-GSBF_Common) |  |
| `p_eReqMode` | [E_PackML_Mode](E_PackML_Mode-%28DUT%29-GSBF_Common) |  |
| `p_nActReqSubState` | `INT` |  |
| `p_nActSubState` | `INT` |  |
| `p_tmStateTime` | `TIME` |  |
