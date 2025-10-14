# CM_Encoder (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Motion/CM_Encoder/CM_Encoder.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Motion/CM_Encoder/CM_Encoder.TcPOU)

## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [Locals](#locals)
- [Methods](#methods)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class CM_Encoder {
        +i_stConfig: ST_CM_Servo_Config
        -IQ_Axis: AXIS_REF
        +m_AddAddOn()
        +m_CalculateBiasOffset()
        +m_FastTask()
        +m_Main()
        +m_NCReadParam()
        +m_NCWriteBoolParam()
        +m_NCWriteParam()
        +m_ResetCalibration()
        +m_SetHomed()
        +m_SetPosition()
        +m_SetServoCommandError()
        +m_UpdateAxisState()
        +m_WritePositionBias()
        +m_AddHmi(): BOOL
        +p_anActiveCamTables
        +p_astCamtableState
        +p_bStaEnable
    }

    class FB_CM_Base {
    }

    CM_Encoder --|> FB_CM_Base : extends

    class ITF_CM_Encoder {
        <<interface>>
    }

    CM_Encoder ..|> ITF_CM_Encoder : implements
```

## Relationships

### Inheritance/Extension

- Extends: [FB_CM_Base](FB_CM_Base-%28POU%29-GBL)
### Interfaces/Implements

- Implements: `ITF_CM_Encoder`

## Related Components

This POU uses the following components:- `FB_AlarmHandler`- `MC_Home`- `MC_ReadParameter`- `MC_ReadParameterSet`- `MC_Reset`- `MC_SetPosition`- `MC_WriteBoolParameter`- `MC_WriteParameter`- `ST_AxisParameterSet`- `ST_CM_Servo_Config`

## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_stConfig` |[ST_CM_Servo_Config](ST_CM_Servo_Config-%28DUT%29-GBL)| `` | Reference to configuration/settings of CM_Encoder |

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `IQ_Axis` |`AXIS_REF`| `` | Axis data |
| `s_stParameterSet` |`ST_AxisParameterSet`| `` |  |
| `s_bHomed` |`BOOL`| `` | Axis homed |
| `s_fSetReferencePosPrev` |`LREAL`| `` | Previous reference position |
| `s_nNCError` |`UDINT`| `` | Actual error of NC |
| `s_nDriveError` |`UDINT`| `` | Actual error of drive |
| `s_bStaError` |`BOOL`| `` |  |
| `s_aitfAddOn` |`ARRAY[1..10] OF ITF_CM_ServoAddOn`| `` | Coupled addons |
| `s_nNrOffAddons` |`INT`| `` |  |
| `s_fbAlmAxis` |`FB_AlarmHandler`| `` | Error message from nc axis. Errorcode in s_stHmi. nErrorCode |
| `s_fbAlmServoCommand` |`FB_AlarmHandler`| `` | Error function commands |
| `s_fbAlmWriteEncoderOffset` |`FB_AlarmHandler`| `` | Timeout uploading encoder offset |
| `s_fbReset` |`MC_Reset`| `` |  |
| `s_fbSetPosition` |`MC_SetPosition`| `` |  |
| `s_fbHome` |`MC_Home`| `` |  |
| `s_fbReadParam` |`MC_ReadParameter`| `` |  |
| `s_fbReadParamSet` |`MC_ReadParameterSet`| `` |  |
| `s_fbWriteParam` |`MC_WriteParameter`| `` |  |
| `s_fbWriteBoolParam` |`MC_WriteBoolParameter`| `` |  |
| `s_stAxisParam` |`ST_AxisParameterSet`| `` |  |


## Methods

<details>
<summary><strong>_m_Alarms</strong></summary>

Monitor alarm conditions (based on input conditions).

</details>

<details>
<summary><strong>_m_CallMCFunctions</strong></summary>

Call MC Functions like MC_Home, MC_Reset, MC_Read/WriteParameter

</details>

<details>
<summary><strong>_m_Init</strong></summary>

Module initialization, set initial data.

</details>

<details>
<summary><strong>_m_ReadAllParameters</strong></summary>

Read entire parameters set of an axis. 
Returns TRUE when parameters were read succesfully.

</details>

<details>
<summary><strong>_m_Reset</strong></summary>

Reset possible alarms - NC reset 
Uses the Beckhoff library function MC_Reset
Returns current step of reset sequencer

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdReset` | `BOOL` | INPUT |  |

</details>

<details>
<summary><strong>m_AddAddOn</strong></summary>

Add AddOn (I_CM_ServoAddOn)

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_itfAddOn` | `ITF_CM_ServoAddOn` | INPUT |  |

</details>

<details>
<summary><strong>m_CalculateBiasOffset</strong></summary>

Calibrate the axis 
Returns TRUE when calculation is ready.

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `q_fStaBiasOffset` | `LREAL` | OUTPUT |  |

</details>

<details>
<summary><strong>m_FastTask</strong></summary>

Call all the fast task function blocks inside this method. 
Returns TRUE when method is called

</details>

<details>
<summary><strong>m_Main</strong></summary>

Main method of the Control Module

</details>

<details>
<summary><strong>m_NCReadParam</strong></summary>

Reads the parameter indicated by the parameter number.
Uses the Beckhoff library function MC_ReadParameter
Returns TRUE when parameter is read.

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdExecute` | `BOOL` | INPUT |  |
| `i_nParameterNumber` | `INT` | INPUT |  |
| `q_fValue` | `LREAL` | OUTPUT |  |
| `q_bError` | `BOOL` | OUTPUT |  |

</details>

<details>
<summary><strong>m_NCWriteBoolParam</strong></summary>

Writes the value given as input to the BOOL-parameter indicated by the parameter number.
Uses the Beckhoff library function MC_WriteBoolParameter
Returns TRUE when BOOL parameter is written.

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdExecute` | `BOOL` | INPUT |  |
| `i_nParameterNumber` | `INT` | INPUT |  |
| `i_bParaBoolValue` | `BOOL` | INPUT |  |
| `q_bError` | `BOOL` | OUTPUT |  |

</details>

<details>
<summary><strong>m_NCWriteParam</strong></summary>

Writes the value given as input to the parameter indicated by the parameter number.
Uses the Beckhoff library function MC_WriteParameter
Returns TRUE when parameter is written.

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdExecute` | `BOOL` | INPUT |  |
| `i_nParameterNumber` | `INT` | INPUT |  |
| `i_nParaLRealValue` | `LREAL` | INPUT |  |
| `q_bError` | `BOOL` | OUTPUT |  |

</details>

<details>
<summary><strong>m_ResetCalibration</strong></summary>

Reset the reference without performing any motion or changing the position.
Uses the Beckhoff library function MC_Home
Returns TRUE when calibration/reference is reset.

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdExecute` | `BOOL` | INPUT |  |

</details>

<details>
<summary><strong>m_SetHomed</strong></summary>

Set the reference without performing any motion or changing position.
Uses the Beckhoff library function MC_Home
 Returns TRUE if reference is set.

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdExecute` | `BOOL` | INPUT |  |

</details>

<details>
<summary><strong>m_SetPosition</strong></summary>

Set the actual Position with i_fPosition.
Uses the Beckhoff library function MC_SetPosition
Returns TRUE if actual position is set with i_fPosition

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdExecute` | `BOOL` | INPUT |  |
| `i_fPosition` | `LREAL` | INPUT |  |
| `i_bMode` | `BOOL` | INPUT |  |

</details>

<details>
<summary><strong>m_SetServoCommandError</strong></summary>

Set Servo Command Error with i_sValue as Error value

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
<summary><strong>m_WritePositionBias</strong></summary>

Write position bias. 
Uses the Beckhoff library function MC_Home.
Write the bias (&#39;AxisEncoderOffset&#39;) from &#39;i_stConfig.fSetReferencePos)&#39; to the axis.

Returns TRUE if servo is referenced AND ready to move.

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdExecute` | `BOOL` | INPUT |  |
| `i_bForceReference` | `BOOL` | INPUT |  |

</details>

## Properties

<details>
<summary><strong>p_anActiveCamTables</strong></summary>

```st
PROPERTY p_anActiveCamTables
```

</details>

<details>
<summary><strong>p_astCamtableState</strong></summary>

```st
PROPERTY p_astCamtableState
```

</details>

<details>
<summary><strong>p_bStaEnable</strong></summary>

```st
PROPERTY p_bStaEnable
```

</details>

<details>
<summary><strong>p_bStaHomed</strong></summary>

```st
PROPERTY p_bStaHomed
```

</details>

<details>
<summary><strong>p_bStaReady</strong></summary>

```st
PROPERTY p_bStaReady
```

</details>

<details>
<summary><strong>p_fStaActAcc</strong></summary>

```st
PROPERTY p_fStaActAcc
```

</details>

<details>
<summary><strong>p_fStaActPos</strong></summary>

```st
PROPERTY p_fStaActPos
```

</details>

<details>
<summary><strong>p_fStaActTorque</strong></summary>

```st
PROPERTY p_fStaActTorque
```

</details>

<details>
<summary><strong>p_fStaActVelo</strong></summary>

```st
PROPERTY p_fStaActVelo
```

</details>

<details>
<summary><strong>p_fStaModuloActPos</strong></summary>

```st
PROPERTY p_fStaModuloActPos
```

</details>

<details>
<summary><strong>p_nStaDriveErrorCode</strong></summary>

```st
PROPERTY p_nStaDriveErrorCode
```

</details>

<details>
<summary><strong>p_nStaModuloActTurns</strong></summary>

```st
PROPERTY p_nStaModuloActTurns
```

</details>

<details>
<summary><strong>p_nStaNCErrorCode</strong></summary>

```st
PROPERTY p_nStaNCErrorCode
```

</details>

<details>
<summary><strong>p_pIQAxis</strong></summary>

```st
PROPERTY p_pIQAxis : POINTER TO AXIS_REF
```

</details>

<details>
<summary><strong>p_rstAxisParameterSet</strong></summary>

```st
PROPERTY p_rstAxisParameterSet
```

</details>

<details>
<summary><strong>p_rstAxisRef</strong></summary>

```st
PROPERTY p_rstAxisRef
```

</details>

<details>
<summary><strong>p_rstAxisStatus</strong></summary>

```st
PROPERTY p_rstAxisStatus
```

</details>

<details>
<summary><strong>p_rstConfig</strong></summary>

```st
PROPERTY p_rstConfig
```

</details>

<details>
<summary><strong>p_stNcToPlc</strong></summary>

```st
PROPERTY p_stNcToPlc
```

</details>

