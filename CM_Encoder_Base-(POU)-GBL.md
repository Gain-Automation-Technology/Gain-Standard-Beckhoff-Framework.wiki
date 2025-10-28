

<div style="display: flex; gap: 12px; margin-bottom: 18px; flex-wrap: wrap;">
	<a href="GBL-library" style="background: #667eea; color: white; padding: 8px 18px; border-radius: 6px; text-decoration: none; font-weight: bold;">⬅️ Back to GBL Library</a>
	<a href="POUs-GBL.md" style="background: #764ba2; color: white; padding: 8px 18px; border-radius: 6px; text-decoration: none; font-weight: bold;">POUs (GBL)</a>
</div>

# CM_Encoder_Base (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Motion/CM_Encoder_Base/CM_Encoder_Base.TcPOU](GBL/POUs/4_Control_Modules/Motion/CM_Encoder_Base/CM_Encoder_Base.TcPOU)
## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Methods](#methods)
## Class Diagram

```mermaid
classDiagram
    class CM_Encoder_Base {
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
        +m_AddHmi() : FB_CM_Base
        +p_anActiveCamTables
        +p_astCamtableState
        +p_bStaHomed
        +p_bStaReady
        +p_fStaActAcc
        +p_fStaActPos
        +p_fStaActSpeed
        +p_fStaActTorque
        +p_fStaModuloActPos
        +p_nStaModuloActTurns
        +p_nStaNCErrorCode
        +p_pIQAxis
        +p_rstAxisParameterSet
        +p_rstAxisRef
        +p_rstAxisStatus
        +p_stNcToPlc
        +p_bAlwManualCtrl : FB_CM_Base
        +p_bStaEnable : FB_CM_Base
        +p_eAlarmState : FB_CM_Base
        +p_itfAlarmCollector : FB_CM_Base
        +p_sInstancePath : FB_Base
    }

    class FB_CM_Base {
    }

    CM_Encoder_Base --|> FB_CM_Base : extends

    class ITF_CM_Encoder_Base {
        <<interface>>
    }

    CM_Encoder_Base ..|> ITF_CM_Encoder_Base : implements
```


## Total Members Overview

| Inherited from | Name | Type | Description |
|---------------|------|------|-------------|
| CM_Encoder_Base | m_AddAddOn | Method | Add AddOn (I_CM_ServoAddOn) |
| CM_Encoder_Base | m_CalculateBiasOffset | Method | Calibrate the axis  Returns TRUE when calculation is ready. |
| CM_Encoder_Base | m_FastTask | Method | Call all the fast task function blocks inside this method.  Returns TRUE when method is called |
| CM_Encoder_Base | m_Main | Method | Main method of the Control Module |
| CM_Encoder_Base | m_NCReadParam | Method | Reads the parameter indicated by the parameter number. Uses the Beckhoff library function MC_ReadParameter Returns TRUE when parameter is read. |
| CM_Encoder_Base | m_NCWriteBoolParam | Method | Writes the value given as input to the BOOL-parameter indicated by the parameter number. Uses the Beckhoff library function MC_WriteBoolParameter Returns TRUE when BOOL parameter is written. |
| CM_Encoder_Base | m_NCWriteParam | Method | Writes the value given as input to the parameter indicated by the parameter number. Uses the Beckhoff library function MC_WriteParameter Returns TRUE when parameter is written. |
| CM_Encoder_Base | m_ResetCalibration | Method | Reset the reference without performing any motion or changing the position. Uses the Beckhoff library function MC_Home Returns TRUE when calibration/reference is reset. |
| CM_Encoder_Base | m_SetHomed | Method | Set the reference without performing any motion or changing position. Uses the Beckhoff library function MC_Home  Returns TRUE if reference is set. |
| CM_Encoder_Base | m_SetPosition | Method | Set the actual Position with i_fPosition. Uses the Beckhoff library function MC_SetPosition Returns TRUE if actual position is set with i_fPosition |
| CM_Encoder_Base | m_SetServoCommandError | Method | Set Servo Command Error with i_sValue as Error value |
| CM_Encoder_Base | m_UpdateAxisState | Method | Update the axis state. |
| CM_Encoder_Base | m_WritePositionBias | Method | Write position bias.  Uses the Beckhoff library function MC_Home. Write the bias (&#39;AxisEncoderOffset&#39;) from &#39;i_stConfig.fSetReferencePos)&#39; to the axis.  Returns TRUE if servo is referenced AND ready to move. |
| CM_Encoder_Base | p_anActiveCamTables | Property |  |
| CM_Encoder_Base | p_astCamtableState | Property |  |
| CM_Encoder_Base | p_bStaHomed | Property |  |
| CM_Encoder_Base | p_bStaReady | Property |  |
| CM_Encoder_Base | p_fStaActAcc | Property |  |
| CM_Encoder_Base | p_fStaActPos | Property |  |
| CM_Encoder_Base | p_fStaActSpeed | Property |  |
| CM_Encoder_Base | p_fStaActTorque | Property |  |
| CM_Encoder_Base | p_fStaModuloActPos | Property |  |
| CM_Encoder_Base | p_nStaModuloActTurns | Property |  |
| CM_Encoder_Base | p_nStaNCErrorCode | Property |  |
| CM_Encoder_Base | p_pIQAxis | Property |  |
| CM_Encoder_Base | p_rstAxisParameterSet | Property |  |
| CM_Encoder_Base | p_rstAxisRef | Property |  |
| CM_Encoder_Base | p_rstAxisStatus | Property |  |
| CM_Encoder_Base | p_stNcToPlc | Property |  |
| FB_CM_Base | m_AddHmi | Method | Method to add HMI. Returns TRUE if HMI is added. |
| FB_CM_Base | p_bAlwManualCtrl | Property |  |
| FB_CM_Base | p_bStaEnable | Property |  |
| FB_CM_Base | p_eAlarmState | Property |  |
| FB_CM_Base | p_itfAlarmCollector | Property |  |
| FB_Base | p_sInstancePath | Property |  |

## Relationships

### Inheritance/Extension

- Extends: [FB_CM_Base](FB_CM_Base-%28POU%29-GBL)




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
<details>
<summary><strong>m_AddHmi <em>(inherited from FB_CM_Base)</em></strong></summary>

Method to add HMI.
Returns TRUE if HMI is added.
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_itfHmi` | `ITF_Hmi_Base` | INPUT |  |
</details>
