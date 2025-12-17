
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

# ITF_Analog_Config (INTERFACE)

[Home](Home) · [Interfaces](Interfaces) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/IO/_DUTs/ITF_Analog_Config.TcIO](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/IO/_DUTs/ITF_Analog_Config.TcIO)

## Contents

- [Class Diagram](#class-diagram)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class ITF_Analog_Config {
        <<interface>>
        +p_bLimitValToMinMax : BOOL
        +p_fInMax : LReal
        +p_fInMin : LReal
        +p_fOutMax : LReal
        +p_fOutMin : LReal
    }

    %% Styling
    classDef interfaceClass fill:#e1bee7,stroke:#8e24aa,stroke-width:2px,stroke-dasharray: 5 5
    class ITF_Analog_Config:::interfaceClass
```

## Properties

| Name | Type | Description |
| ---- | ---- | ----------- |
| `p_bLimitValToMinMax` | `BOOL` | Get/Set configuration |
| `p_fInMax` | `LReal` | Get/Set configuration |
| `p_fInMin` | `LReal` | Get/Set configuration |
| `p_fOutMax` | `LReal` | Get/Set configuration |
| `p_fOutMin` | `LReal` | Get/Set configuration |
