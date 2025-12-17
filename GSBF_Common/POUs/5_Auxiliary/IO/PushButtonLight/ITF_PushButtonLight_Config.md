
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

# ITF_PushButtonLight_Config (INTERFACE)

[Home](Home) · [Interfaces](Interfaces) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/IO/PushButtonLight/_Config/ITF_PushButtonLight_Config.TcIO](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/IO/PushButtonLight/_Config/ITF_PushButtonLight_Config.TcIO)

## Contents

- [Class Diagram](#class-diagram)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class ITF_PushButtonLight_Config {
        <<interface>>
        +p_itfLight : ITF_Light_Config
        +p_itfPushButton : ITF_DigitalInput_Config
    }

    %% Styling
    classDef interfaceClass fill:#e1bee7,stroke:#8e24aa,stroke-width:2px,stroke-dasharray: 5 5
    class ITF_PushButtonLight_Config:::interfaceClass
```

## Properties

| Name | Type | Description |
| ---- | ---- | ----------- |
| `p_itfLight` | [ITF_Light_Config](GSBF_Common/POUs/5_Auxiliary/IO/Light/_Config/ITF_Light_Config) | Get/Set configuration |
| `p_itfPushButton` | [ITF_DigitalInput_Config](GSBF_Common/POUs/5_Auxiliary/IO/DigitalInput/_Config/ITF_DigitalInput_Config) | Get/Set configuration |
