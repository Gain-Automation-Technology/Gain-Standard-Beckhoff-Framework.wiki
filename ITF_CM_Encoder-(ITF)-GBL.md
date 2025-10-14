# ITF_CM_Encoder (INTERFACE)

[Home](Home) · [Interfaces](Interfaces) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Motion/CM_Encoder/_DUTs/ITF_CM_Encoder.TcIO](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Motion/CM_Encoder/_DUTs/ITF_CM_Encoder.TcIO)

## Contents

- [Class Diagram](#class-diagram)
- [Methods](#methods)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class ITF_CM_Encoder {
        <<interface>>
        +p_bAlwManualCtrl : BOOL
        +p_bStaHomed : BOOL
        +p_bStaReady : BOOL
        +p_fStaActAcc : LREAL
        +p_fStaActPos : LREAL
        +p_fStaActTorque : LREAL
        +p_fStaActVelo : LREAL
        +p_fStaModuloActPos : LREAL
        +p_nStaDriveErrorCode : UDINT
        +p_nStaModuloActTurns : DINT
        +m_AddAddOn()
        +m_CalculateBiasOffset() BOOL
        +m_NCReadParam() BOOL;
        +m_NCWriteBoolParam() BOOL
        +m_NCWriteParam() BOOL
        +m_ResetCalibration() BOOL;
        +m_SetHomed() BOOL
        +m_SetPosition() BOOL
        +m_SetServoCommandError()
        +m_UpdateAxisState()
        +m_WritePositionBias() BOOL
    }

    %% Styling
    classDef interfaceClass fill:#e1bee7,stroke:#8e24aa,stroke-width:2px,stroke-dasharray: 5 5
    class ITF_CM_Encoder interfaceClass
```

## Methods

<details>
<summary><strong>m_AddAddOn</strong></summary>

Add AddOn (I_CM_ServoAddOn)

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_itfAddOn` | `ITF_CM_ServoAddOn` | INPUT |  |

</details>

<details>
<summary><strong>m_CalculateBiasOffset</strong> → BOOL</summary>

Calibrate the axis

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `q_fStaBiasOffset` | `LREAL` | OUTPUT |  |

#### Returns
**BOOL**
</details>

<details>
<summary><strong>m_NCReadParam</strong> → BOOL;</summary>

Reads the parameter indicated by the parameter number

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdExecute` | `BOOL` | INPUT |  |
| `i_nParameterNumber` | `INT` | INPUT |  |
| `q_fValue` | `LREAL` | OUTPUT |  |
| `q_bError` | `BOOL` | OUTPUT |  |

#### Returns
**BOOL;**
</details>

<details>
<summary><strong>m_NCWriteBoolParam</strong> → BOOL</summary>

Writes the value given as input to the BOOL-parameter indicated by the parameter number

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdExecute` | `BOOL` | INPUT |  |
| `i_nParameterNumber` | `INT` | INPUT |  |
| `i_bParaBoolValue` | `BOOL` | INPUT |  |
| `q_bError` | `BOOL` | OUTPUT |  |

#### Returns
**BOOL**
</details>

<details>
<summary><strong>m_NCWriteParam</strong> → BOOL</summary>

Writes the value given as input to the parameter indicated by the parameter number

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdExecute` | `BOOL` | INPUT |  |
| `i_nParameterNumber` | `INT` | INPUT |  |
| `i_nParaLRealValue` | `LREAL` | INPUT |  |
| `q_bError` | `BOOL` | OUTPUT |  |

#### Returns
**BOOL**
</details>

<details>
<summary><strong>m_ResetCalibration</strong> → BOOL;</summary>

Reset the reference

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdExecute` | `BOOL` | INPUT |  |

#### Returns
**BOOL;**
</details>

<details>
<summary><strong>m_SetHomed</strong> → BOOL</summary>

Set the reference

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdExecute` | `BOOL` | INPUT |  |

#### Returns
**BOOL**
</details>

<details>
<summary><strong>m_SetPosition</strong> → BOOL</summary>

Set the actual Position with i_fPosition

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdExecute` | `BOOL` | INPUT |  |
| `i_fPosition` | `LREAL` | INPUT |  |
| `i_bMode` | `BOOL` | INPUT |  |

#### Returns
**BOOL**
</details>

<details>
<summary><strong>m_SetServoCommandError</strong></summary>

Set Servo Command Error wit i_sValue as Error value

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_sValue` | `STRING` | INPUT |  |

</details>

<details>
<summary><strong>m_UpdateAxisState</strong></summary>

Update the axis state.

</details>

<details>
<summary><strong>m_WritePositionBias</strong> → BOOL</summary>

Set position bias

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdExecute` | `BOOL` | INPUT |  |
| `i_bForceReference` | `BOOL` | INPUT |  |

#### Returns
**BOOL**
</details>

## Properties

<details>
<summary><strong>p_bAlwManualCtrl</strong></summary>

Get i_bAlwManualCtrl

```st
PROPERTY p_bAlwManualCtrl : BOOL
```

**Access:** Read

</details>

<details>
<summary><strong>p_bStaHomed</strong></summary>

Get the status of the axis reference. TRUE = Axis is referenced, FALSE = Axis is not referenced.

```st
PROPERTY p_bStaHomed : BOOL
```

**Access:** Read

</details>

<details>
<summary><strong>p_bStaReady</strong></summary>

Get status servo is ready to move

```st
PROPERTY p_bStaReady : BOOL
```

**Access:** Read

</details>

<details>
<summary><strong>p_fStaActAcc</strong></summary>

Get actual acceleration

```st
PROPERTY p_fStaActAcc : LREAL
```

**Access:** Read

</details>

<details>
<summary><strong>p_fStaActPos</strong></summary>

Get actual position

```st
PROPERTY p_fStaActPos : LREAL
```

**Access:** Read

</details>

<details>
<summary><strong>p_fStaActTorque</strong></summary>

Get fActualTorque

```st
PROPERTY p_fStaActTorque : LREAL
```

**Access:** Read

</details>

<details>
<summary><strong>p_fStaActVelo</strong></summary>

Get actual velocity

```st
PROPERTY p_fStaActVelo : LREAL
```

**Access:** Read

</details>

<details>
<summary><strong>p_fStaModuloActPos</strong></summary>

Get actual position modulo

```st
PROPERTY p_fStaModuloActPos : LREAL
```

**Access:** Read

</details>

<details>
<summary><strong>p_nStaDriveErrorCode</strong></summary>

Get s_nDriveError

```st
PROPERTY p_nStaDriveErrorCode : UDINT
```

**Access:** Read

</details>

<details>
<summary><strong>p_nStaModuloActTurns</strong></summary>

Get turns modulo

```st
PROPERTY p_nStaModuloActTurns : DINT
```

**Access:** Read

</details>

<details>
<summary><strong>p_nStaNCErrorCode</strong></summary>

Get s_nNCError

```st
PROPERTY p_nStaNCErrorCode : UDINT
```

**Access:** Read

</details>

<details>
<summary><strong>p_pIQAxis</strong></summary>

```st
PROPERTY p_pIQAxis : POINTER TO AXIS_REF
```

**Access:** Read

</details>

<details>
<summary><strong>p_rstAxisParameterSet</strong></summary>

Get reference of s_stParameterSet

```st
PROPERTY p_rstAxisParameterSet : REFERENCE TO ST_AxisParameterSet
```

**Access:** Read

</details>

<details>
<summary><strong>p_rstAxisRef</strong></summary>

Get reference of IQ_Axis

```st
PROPERTY p_rstAxisRef : REFERENCE TO AXIS_REF
```

**Access:** Read

</details>

<details>
<summary><strong>p_rstAxisStatus</strong></summary>

Get reference of IQ_Axis.Status

```st
PROPERTY p_rstAxisStatus : REFERENCE TO ST_AxisStatus
```

**Access:** Read

</details>

<details>
<summary><strong>p_rstConfig</strong></summary>

Get i_stConfig

```st
PROPERTY p_rstConfig : REFERENCE TO ST_CM_Servo_Config;
```

**Access:** Read

</details>

<details>
<summary><strong>p_stNcToPlc</strong></summary>

Get values of NCTOPLC

```st
PROPERTY p_stNcToPlc : NCTOPLC_AXIS_REF
```

**Access:** Read

</details>

