
<div style="margin-bottom: 12px;">
	<a href="../" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

# FB_CM_MotorVFD_Lenze_i5xx_Statistics (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Motor/CM_MotorVFD/CM_MotorVFD_Lenze_i5xx/_DUTs/FB_CM_MotorVFD_Lenze_i5xx_Statistics.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Motor/CM_MotorVFD/CM_MotorVFD_Lenze_i5xx/_DUTs/FB_CM_MotorVFD_Lenze_i5xx_Statistics.TcPOU)

## Contents

- [Class Diagram](#class-diagram)

## Class Diagram

```mermaid
classDiagram
    class FB_CM_MotorVFD_Lenze_i5xx_Statistics {
        +m_AddHmi(): BOOL
    }

    class FB_CM_MotorVFD_Base_Statistics {
    }

    FB_CM_MotorVFD_Lenze_i5xx_Statistics --|> FB_CM_MotorVFD_Base_Statistics : extends

    class ITF_CM_MotorVFD_Lenze_i5xx_Statistics {
        <<interface>>
    }

    FB_CM_MotorVFD_Lenze_i5xx_Statistics ..|> ITF_CM_MotorVFD_Lenze_i5xx_Statistics : implements
```

## Relationships

### Inheritance/Extension

- Extends: [FB_CM_MotorVFD_Base_Statistics](FB_CM_MotorVFD_Base_Statistics-%28POU%29-GBL)
### Interfaces/Implements

- Implements: `ITF_CM_MotorVFD_Lenze_i5xx_Statistics`


