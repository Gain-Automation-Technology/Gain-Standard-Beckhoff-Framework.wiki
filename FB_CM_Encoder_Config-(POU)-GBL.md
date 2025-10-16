
<div style="margin-bottom: 12px;">
	<a href="../" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

# FB_CM_Encoder_Config (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Motion/CM_Encoder/_Config/FB_CM_Encoder_Config.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Motion/CM_Encoder/_Config/FB_CM_Encoder_Config.TcPOU)

## Contents

- [Class Diagram](#class-diagram)

## Class Diagram

```mermaid
classDiagram
    class FB_CM_Encoder_Config {
        +m_AddHmi(): BOOL
    }

    class FB_CM_Encoder_Base_Config {
    }

    FB_CM_Encoder_Config --|> FB_CM_Encoder_Base_Config : extends

    class ITF_CM_Encoder_Config {
        <<interface>>
    }

    FB_CM_Encoder_Config ..|> ITF_CM_Encoder_Config : implements
```

## Relationships

### Inheritance/Extension

- Extends: [FB_CM_Encoder_Base_Config](FB_CM_Encoder_Base_Config-%28POU%29-GBL)
### Interfaces/Implements

- Implements: `ITF_CM_Encoder_Config`


