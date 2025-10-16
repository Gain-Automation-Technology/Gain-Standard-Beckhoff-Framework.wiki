
<div style="margin-bottom: 12px;">
	<a href="../" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

# FB_CM_Encoder_Hardware (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Motion/CM_Encoder/_Hardware/FB_CM_Encoder_Hardware.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Motion/CM_Encoder/_Hardware/FB_CM_Encoder_Hardware.TcPOU)

## Contents

- [Class Diagram](#class-diagram)

## Class Diagram

```mermaid
classDiagram
    class FB_CM_Encoder_Hardware {
        +m_AddHmi(): BOOL
    }

    class FB_Base {
    }

    FB_CM_Encoder_Hardware --|> FB_Base : extends

    class ITF_CM_Encoder_Hardware {
        <<interface>>
    }

    FB_CM_Encoder_Hardware ..|> ITF_CM_Encoder_Hardware : implements
```

## Relationships

### Inheritance/Extension

- Extends: [FB_Base](FB_Base-%28POU%29-GBL)
### Interfaces/Implements

- Implements: `ITF_CM_Encoder_Hardware`


