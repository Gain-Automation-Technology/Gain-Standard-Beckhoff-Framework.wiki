
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

# ITF_CM_ValveAnalog_Hardware (INTERFACE)

[Home](Home) · [Interfaces](Interfaces) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/4_Control_Modules/Valve/CM_ValveAnalog/_Hardware/ITF_CM_ValveAnalog_Hardware.TcIO](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Valve/CM_ValveAnalog/_Hardware/ITF_CM_ValveAnalog_Hardware.TcIO)

## Contents

- [Class Diagram](#class-diagram)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class ITF_CM_ValveAnalog_Hardware {
        <<interface>>
        +p_itfActPosition : ITF_AnalogInput
        +p_itfReqPosition : ITF_AnalogOutput
    }

    %% Styling
    classDef interfaceClass fill:#e1bee7,stroke:#8e24aa,stroke-width:2px,stroke-dasharray: 5 5
    class ITF_CM_ValveAnalog_Hardware:::interfaceClass
```

## Properties

<details>
<summary><strong>p_itfActPosition</strong> : <a href="ITF_AnalogInput-%28ITF%29-GSBF_Common">ITF_AnalogInput</a></summary>

Get/Set hardware interface

```st
PROPERTY p_itfActPosition : ITF_AnalogInput
```

**Access:** Read

</details>

<details>
<summary><strong>p_itfReqPosition</strong> : <a href="ITF_AnalogOutput-%28ITF%29-GSBF_Common">ITF_AnalogOutput</a></summary>

Get/Set hardware interface

```st
PROPERTY p_itfReqPosition : ITF_AnalogOutput
```

**Access:** Read

</details>

