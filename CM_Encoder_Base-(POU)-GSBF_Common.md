
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/4_Control_Modules/Motion/CM_Encoder_Base/CM_Encoder_Base.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Motion/CM_Encoder_Base/CM_Encoder_Base.TcPOU)


# CM_Encoder_Base (FUNCTION_BLOCK)




## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [Properties](#properties)
- [Methods](#methods)

This control module can be used for encoders.
 The control module takes i_stConfig (REFERENCE TO ST_CM_Servo_Config) as input.
Here the configuration of the encoder can be set (Reference, alarms, axis type, whether the motor has a broke or not, etc)
As output it gives the status of the servo (ready or not ready), the actual position, actual speed, actual acceleration, etc.
This control module also gives the possibility to Read/Write certain parameters, to set or reset the reference, to calibrate the axis, etc.

## Class Diagram
```mermaid
classDiagram
    class CM_Encoder_Base {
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
        +m_setServoCommandError()
        +m_UpdateAxisState()
        +m_WritePositionBias()
        +m_AddHmi() : FB_CM_Base
    }

    class FB_CM_Base {
    }

    CM_Encoder_Base --|> FB_CM_Base : extends

    class ITF_CM_Encoder_Base {
        <<interface>>
    }

    CM_Encoder_Base ..|> ITF_CM_Encoder_Base : implements
```

## Inputs
| Name | Type | Inherited From | Description |
| ---- | ---- | -------------- | ----------- |
| `i_bReqEnable` | `BOOL` | FB_CM_Base | Request to enable the module. When not enabled then all actions and alarms are disabled. |
| `i_bReqReset` | `BOOL` | FB_CM_Base | Request reset of all alarms. |
| `i_bAlwManualCtrl` | `BOOL` | FB_CM_Base | Allow manual control from HMI block |
| `i_bReqSimulation` | `BOOL` | FB_CM_Base | Request simulation, no hardware used/needed |
| `i_itfAlarmCollector_Parent` | `` | FB_CM_Base | Interface of the parent alarm collector |









## Properties
| Name | Type | DataType | Description |
| ---- | ---- | ---------- | ----------- |
| `p_anActiveCamTables` | `ARRAY [0..7] OF UINT` | CM_Encoder_Base | // Active cam tables |
| `p_astCamtableState` | `` | CM_Encoder_Base | Couple state of each active cam table |
| `p_bStaHomed` | `BOOL` | CM_Encoder_Base | Get the status of the axis reference. TRUE = Axis is referenced, FALSE = Axis is not referenced. |
| `p_bStaReady` | `BOOL` | CM_Encoder_Base | Get status servo is ready to move |
| `p_fStaActAcc` | `LREAL` | CM_Encoder_Base | Get actual acceleration |
| `p_fStaActPos` | `LREAL` | CM_Encoder_Base | Get actual position |
| `p_fStaActSpeed` | `LREAL` | CM_Encoder_Base | Get actual velocity |
| `p_fStaActTorque` | `LREAL` | CM_Encoder_Base | Get fActualTorque |
| `p_fStaModuloActPos` | `LREAL` | CM_Encoder_Base | Get actual position modulo |
| `p_nStaModuloActTurns` | `DINT` | CM_Encoder_Base | Get turns modulo |
| `p_nStaNCErrorCode` | `UDINT` | CM_Encoder_Base | Get s_nNCError |
| `p_pIQAxis` | `` | CM_Encoder_Base |  |
| `p_rstAxisParameterSet` | `` | CM_Encoder_Base | Get reference of s_stParameterSet |
| `p_rstAxisRef` | `` | CM_Encoder_Base | Get reference of IQ_Axis |
| `p_rstAxisStatus` | `` | CM_Encoder_Base | Get reference of IQ_Axis.Status |
| `p_stNcToPlc` | `` | CM_Encoder_Base | Get values of NCTOPLC |
| `p_bAlwManualCtrl` | `bool` | FB_CM_Base | Get 'Allow Manual Control'  status |
| `p_bStaEnable` | `BOOL` | FB_CM_Base | Get 'Enabled'  status |
| `p_eAlarmState` | `` | FB_CM_Base | Highest active alarm state |
| `p_itfAlarmCollector` | `` | FB_CM_Base | Status of the Alarm Collector |
| `p_sInstancePath` | `` | FB_Base |  |

## Methods
<details>
<summary><strong>m_AddAddOn</strong></summary>

Add AddOn (I_CM_ServoAddOn)
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_itfAddOn` | `` | INPUT | Interface I_CM_ServoAddOn |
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
| `i_bCmdExecute` | `BOOL` | INPUT | Re-start sequencer, one cycle high |
| `i_nParameterNumber` | `INT` | INPUT | Parameter number to read |
| `q_fValue` | `LREAL` | OUTPUT | Readed parameter value |
| `q_bError` | `BOOL` | OUTPUT | Reading error |
</details>
<details>
<summary><strong>m_NCWriteBoolParam</strong></summary>

Writes the value given as input to the BOOL-parameter indicated by the parameter number.
Uses the Beckhoff library function MC_WriteBoolParameter
Returns TRUE when BOOL parameter is written.
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdExecute` | `BOOL` | INPUT | Re-start sequencer, one cycle high |
| `i_nParameterNumber` | `INT` | INPUT | Parameter number to write |
| `i_bParaBoolValue` | `BOOL` | INPUT | Value to write |
| `q_bError` | `BOOL` | OUTPUT | Writing error |
</details>
<details>
<summary><strong>m_NCWriteParam</strong></summary>

Writes the value given as input to the parameter indicated by the parameter number.
Uses the Beckhoff library function MC_WriteParameter
Returns TRUE when parameter is written.
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdExecute` | `BOOL` | INPUT | Re-start sequencer, one cycle high |
| `i_nParameterNumber` | `INT` | INPUT | Parameter number to write |
| `i_nParaLRealValue` | `LREAL` | INPUT | Value to write |
| `q_bError` | `BOOL` | OUTPUT | Writing error |
</details>
<details>
<summary><strong>m_ResetCalibration</strong></summary>

Reset the reference without performing any motion or changing the position.
Uses the Beckhoff library function MC_Home
Returns TRUE when calibration/reference is reset.
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdExecute` | `BOOL` | INPUT | Re-start sequencer, one cycle high |
</details>
<details>
<summary><strong>m_SetHomed</strong></summary>

Set the reference without performing any motion or changing position.
Uses the Beckhoff library function MC_Home
 Returns TRUE if reference is set.
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdExecute` | `BOOL` | INPUT | Re-start sequencer, one cycle high |
</details>
<details>
<summary><strong>m_SetPosition</strong></summary>

Set the actual Position with i_fPosition.
Uses the Beckhoff library function MC_SetPosition
Returns TRUE if actual position is set with i_fPosition
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdExecute` | `BOOL` | INPUT | Re-start sequencer, one cycle high |
| `i_fPosition` | `LREAL` | INPUT | New actual position |
| `i_bMode` | `BOOL` | INPUT | Relative =True, Absolute = False(Default) |
</details>
<details>
<summary><strong>m_setServoCommandError</strong></summary>

Set servo command error
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_sMessage` | `STRING` | INPUT | Error Value |
</details>
<details>
<summary><strong>m_UpdateAxisState</strong></summary>

Update the axis state.
</details>
<details>
<summary><strong>m_WritePositionBias</strong></summary>

Write position bias. 
Uses the Beckhoff library function MC_Home.
Write the bias ('AxisEncoderOffset') from 'i_stConfig.fSetReferencePos)' to the axis.

Returns TRUE if servo is referenced AND ready to move.
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdExecute` | `BOOL` | INPUT | Re-start sequencer, one cycle high |
| `i_bForceReference` | `BOOL` | INPUT | Do allways a reference also when the axis is already referenced |
</details>
<details>
<summary><strong>m_AddHmi <em>(inherited from <a href="FB_CM_Base-%28POU%29-GSBF_Common">FB_CM_Base</a>)</em></strong> → <a href="ITF_Hmi_Base-%28ITF%29-GSBF_Common">ITF_Hmi_Base</a></summary>

Method to add HMI.
Returns TRUE if HMI is added.
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_itfHmi` | `` | INPUT | Hmi interface |
#### Returns
**ITF_Hmi_Base**
</details>
