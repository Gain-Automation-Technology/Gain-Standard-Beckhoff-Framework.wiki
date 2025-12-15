
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

# ITF_CM_Motor_Base_Config (INTERFACE)

[Home](Home) · [Interfaces](Interfaces) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/4_Control_Modules/Motor/CM_Motor_Base/_Config/ITF_CM_Motor_Base_Config.TcIO](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Motor/CM_Motor_Base/_Config/ITF_CM_Motor_Base_Config.TcIO)

## Contents

- [Class Diagram](#class-diagram)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class ITF_CM_Motor_Base_Config {
        <<interface>>
        +p_bCfgEnableReverse : BOOL
        +p_tmCfgOutputStartDelay : TIME
        +p_tmCfgReversingDelay : TIME
        +p_tmCfgStartDelay : TIME
    }

    %% Styling
    classDef interfaceClass fill:#e1bee7,stroke:#8e24aa,stroke-width:2px,stroke-dasharray: 5 5
    class ITF_CM_Motor_Base_Config:::interfaceClass
```

## Properties

| Name | Type | Description |
| ---- | ---- | ----------- |
| `p_bCfgEnableReverse` | `BOOL` | Get/Set configuration |
| `p_tmCfgOutputStartDelay` | `TIME` | Get/Set configuration |
| `p_tmCfgReversingDelay` | `TIME` | Get/Set configuration |
| `p_tmCfgStartDelay` | `TIME` | Get/Set configuration |
