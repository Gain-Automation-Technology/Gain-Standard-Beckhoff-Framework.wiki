
<div style="margin-bottom: 12px;">
	<a href="../" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

# FB_CM_MotorVFD_Lenze_i5xx_Config (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Motor/CM_MotorVFD/CM_MotorVFD_Lenze_i5xx/_DUTs/FB_CM_MotorVFD_Lenze_i5xx_Config.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Motor/CM_MotorVFD/CM_MotorVFD_Lenze_i5xx/_DUTs/FB_CM_MotorVFD_Lenze_i5xx_Config.TcPOU)

## Contents

- [Class Diagram](#class-diagram)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class FB_CM_MotorVFD_Lenze_i5xx_Config {
        +m_AddHmi(): BOOL
        +p_fCfgvelocityScaling_HmiMax
        +p_fCfgvelocityScaling_HmiMin
        +p_fCfgvelocityScaling_RpmMax
    }

    class FB_CM_MotorVFD_Base_Config {
    }

    FB_CM_MotorVFD_Lenze_i5xx_Config --|> FB_CM_MotorVFD_Base_Config : extends

    class ITF_CM_MotorVFD_Lenze_i5xx_Config {
        <<interface>>
    }

    FB_CM_MotorVFD_Lenze_i5xx_Config ..|> ITF_CM_MotorVFD_Lenze_i5xx_Config : implements
```

## Relationships

### Inheritance/Extension

- Extends: [FB_CM_MotorVFD_Base_Config](FB_CM_MotorVFD_Base_Config-%28POU%29-GBL)
### Interfaces/Implements

- Implements: `ITF_CM_MotorVFD_Lenze_i5xx_Config`


## Properties

<details>
<summary><strong>p_fCfgvelocityScaling_HmiMax</strong></summary>

```st
PROPERTY p_fCfgvelocityScaling_HmiMax : LREAL
```

</details>

<details>
<summary><strong>p_fCfgvelocityScaling_HmiMin</strong></summary>

```st
PROPERTY p_fCfgvelocityScaling_HmiMin : LREAL
```

</details>

<details>
<summary><strong>p_fCfgvelocityScaling_RpmMax</strong></summary>

```st
PROPERTY p_fCfgvelocityScaling_RpmMax : LREAL
```

</details>

<details>
<summary><strong>p_fCfgvelocityScaling_RpmMin</strong></summary>

```st
PROPERTY p_fCfgvelocityScaling_RpmMin : LREAL
```

</details>

<details>
<summary><strong>p_rastCfgDriveParameters</strong></summary>

```st
PROPERTY p_rastCfgDriveParameters : REFERENCE TO ARRAY[0..Param_Machine.c_nCmMotorVfdLenzeI5xx_NrOfDriveParams - 1] OF ST_CM_MotorVFD_Lenze_i5xx_CoE_ServiceDataObject
```

</details>

<details>
<summary><strong>p_rastCfgMotorParameter</strong></summary>

```st
PROPERTY p_rastCfgMotorParameter : REFERENCE TO ARRAY[0..Param_Machine.c_nCmMotorVfdLenzeI5xx_NrOfMotorParams - 1] OF ST_CM_MotorVFD_Lenze_i5xx_Parameter
```

</details>

<details>
<summary><strong>p_rstCfgAlmCommFault</strong></summary>

```st
PROPERTY p_rstCfgAlmCommFault : REFERENCE TO ST_AlarmHandler_Config
```

</details>

<details>
<summary><strong>p_rstCfgAlmDriveError</strong></summary>

```st
PROPERTY p_rstCfgAlmDriveError : REFERENCE TO ST_AlarmHandler_Config
```

</details>

<details>
<summary><strong>p_rstCfgAlmDriveInitFault</strong></summary>

```st
PROPERTY p_rstCfgAlmDriveInitFault : REFERENCE TO ST_AlarmHandler_Config
```

</details>

<details>
<summary><strong>p_rstCfgAlmDriveNotReady</strong></summary>

```st
PROPERTY p_rstCfgAlmDriveNotReady : REFERENCE TO ST_AlarmHandler_Config
```

</details>

<details>
<summary><strong>p_rstCfgAlmDriveWarning</strong></summary>

```st
PROPERTY p_rstCfgAlmDriveWarning : REFERENCE TO ST_AlarmHandler_Config
```

</details>

<details>
<summary><strong>p_rstCfgAlmParamRangeFault</strong></summary>

```st
PROPERTY p_rstCfgAlmParamRangeFault : REFERENCE TO ST_AlarmHandler_Config
```

</details>

<details>
<summary><strong>p_rstCfgAlmParamReadFault</strong></summary>

```st
PROPERTY p_rstCfgAlmParamReadFault : REFERENCE TO ST_AlarmHandler_Config
```

</details>

<details>
<summary><strong>p_rstCfgAlmParamWriteFault</strong></summary>

```st
PROPERTY p_rstCfgAlmParamWriteFault : REFERENCE TO ST_AlarmHandler_Config
```

</details>

<details>
<summary><strong>p_rstCfgAlmSlaveStateFault</strong></summary>

```st
PROPERTY p_rstCfgAlmSlaveStateFault : REFERENCE TO ST_AlarmHandler_Config
```

</details>

<details>
<summary><strong>p_tmCfgDriveStartUpTime</strong></summary>

```st
PROPERTY p_tmCfgDriveStartUpTime : TIME
```

</details>

