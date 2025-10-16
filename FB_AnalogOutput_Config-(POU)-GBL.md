
<div style="margin-bottom: 12px;">
	<a href="../" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

# FB_AnalogOutput_Config (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/IO/AnalogOutput/_Config/FB_AnalogOutput_Config.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/IO/AnalogOutput/_Config/FB_AnalogOutput_Config.TcPOU)

## Contents

- [Class Diagram](#class-diagram)

## Class Diagram

```mermaid
classDiagram
    class FB_AnalogOutput_Config {
        +m_AddHmi(): BOOL
    }

    class FB_Analog_Config {
    }

    FB_AnalogOutput_Config --|> FB_Analog_Config : extends

    class ITF_AnalogOutput_config {
        <<interface>>
    }

    FB_AnalogOutput_Config ..|> ITF_AnalogOutput_config : implements
```

## Relationships

### Inheritance/Extension

- Extends: [FB_Analog_Config](FB_Analog_Config-%28POU%29-GBL)
### Interfaces/Implements

- Implements: `ITF_AnalogOutput_config`


