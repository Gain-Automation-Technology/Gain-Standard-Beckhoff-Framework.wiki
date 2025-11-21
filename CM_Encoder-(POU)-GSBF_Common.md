[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

# CM_Encoder (FUNCTION_BLOCK)

Source: [GSBF_Common/POUs/4_Control_Modules/Motion/CM_Encoder/CM_Encoder.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Motion/CM_Encoder/CM_Encoder.TcPOU)

## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
| ---- | ---- | -------- | -------------- | ----------- |
| `p_itfAlarms` | Property | `ITF_CM_Encoder_Alarms` | | Gets the interface to the alarms |
| `p_itfConfig` | Property | `ITF_CM_Encoder_Config` | | Gets the interface to the configuration |
| `p_itfHardware` | Property | `ITF_CM_Encoder_Hardware` | | Gets the interface to the hardware |
| `p_itfStatistics` | Property | `ITF_CM_Base_Statistics` | | Gets the interface to the Statistics |
| `m_AddAddOn` | Method | `ITF_CM_ServoAddOn` | CM_Encoder_Base | Add AddOn (I_CM_ServoAddOn) |
| `m_CalculateBiasOffset` | Method | `LREAL` | CM_Encoder_Base | Calibrate the axis 
Returns TRUE when calculation is ready. |
| `m_FastTask` | Method | `BOOL` | CM_Encoder_Base | Call all the fast task function blocks inside this method. 
Returns TRUE when method is called |
| `m_Main` | Method | `INT` | CM_Encoder_Base | Main method of the Control Module |
| `m_NCReadParam` | Method | `BOOL` | CM_Encoder_Base | Reads the parameter indicated by the parameter number.
Uses the Beckhoff library function MC_ReadParameter
Returns TRUE when parameter is read. |
| `m_NCWriteBoolParam` | Method | `BOOL` | CM_Encoder_Base | Writes the value given as input to the BOOL-parameter indicated by the parameter number.
Uses the Beckhoff library function MC_WriteBoolParameter
Returns TRUE when BOOL parameter is written. |
| `m_NCWriteParam` | Method | `BOOL` | CM_Encoder_Base | Writes the value given as input to the parameter indicated by the parameter number.
Uses the Beckhoff library function MC_WriteParameter
Returns TRUE when parameter is written. |
| `m_ResetCalibration` | Method | `BOOL` | CM_Encoder_Base | Reset the reference without performing any motion or changing the position.
Uses the Beckhoff library function MC_Home
Returns TRUE when calibration/reference is reset. |
| `m_SetHomed` | Method | `BOOL` | CM_Encoder_Base | Set the reference without performing any motion or changing position.
Uses the Beckhoff library function MC_Home
 Returns TRUE if reference is set. |
| `m_SetPosition` | Method | `BOOL` | CM_Encoder_Base | Set the actual Position with i_fPosition.
Uses the Beckhoff library function MC_SetPosition
Returns TRUE if actual position is set with i_fPosition |
| `m_setServoCommandError` | Method | `` | CM_Encoder_Base | Set servo command error |
| `m_UpdateAxisState` | Method | `` | CM_Encoder_Base | Update the axis state. |
| `m_WritePositionBias` | Method | `BOOL` | CM_Encoder_Base | Write position bias. 
Uses the Beckhoff library function MC_Home.
Write the bias ('AxisEncoderOffset') from 'i_stConfig.fSetReferencePos)' to the axis.

Returns TRUE if servo is referenced AND ready to move. |
| `m_AddHmi` | Method | `ITF_Hmi_Base` | FB_CM_Base | Method to add HMI.
Returns TRUE if HMI is added. |
| `m_Main` | Method | `` | FB_CM_Base | Main method of the FB |
| `m_Main` | Method | `` | FB_Base | Main method of the FB |
| `p_anActiveCamTables` | Property | `ARRAY [0..7] OF UINT` | CM_Encoder_Base | // Active cam tables |
| `p_astCamtableState` | Property | `ARRAY[0..7] OF NCTOPLC_AXIS_REF_CAMCOUPLINGSTATE` | CM_Encoder_Base | Couple state of each active cam table |
| `p_bStaHomed` | Property | `BOOL` | CM_Encoder_Base | Get the status of the axis reference. TRUE = Axis is referenced, FALSE = Axis is not referenced. |
| `p_bStaReady` | Property | `BOOL` | CM_Encoder_Base | Get status servo is ready to move |
| `p_fStaActAcc` | Property | `LREAL` | CM_Encoder_Base | Get actual acceleration |
| `p_fStaActPos` | Property | `LREAL` | CM_Encoder_Base | Get actual position |
| `p_fStaActSpeed` | Property | `LREAL` | CM_Encoder_Base | Get actual velocity |
| `p_fStaActTorque` | Property | `LREAL` | CM_Encoder_Base | Get fActualTorque |
| `p_fStaModuloActPos` | Property | `LREAL` | CM_Encoder_Base | Get actual position modulo |
| `p_nStaModuloActTurns` | Property | `DINT` | CM_Encoder_Base | Get turns modulo |
| `p_nStaNCErrorCode` | Property | `UDINT` | CM_Encoder_Base | Get s_nNCError |
| `p_pIQAxis` | Property | `POINTER TO AXIS_REF` | CM_Encoder_Base |  |
| `p_rstAxisParameterSet` | Property | `REFERENCE TO ST_AxisParameterSet` | CM_Encoder_Base | Get reference of s_stParameterSet |
| `p_rstAxisRef` | Property | `REFERENCE TO AXIS_REF` | CM_Encoder_Base | Get reference of IQ_Axis |
| `p_rstAxisStatus` | Property | `REFERENCE TO ST_AxisStatus` | CM_Encoder_Base | Get reference of IQ_Axis.Status |
| `p_stNcToPlc` | Property | `NCTOPLC_AXIS_REF` | CM_Encoder_Base | Get values of NCTOPLC |
| `p_bAlwManualCtrl` | Property | `bool` | FB_CM_Base | Get 'Allow Manual Control'  status |
| `p_bStaEnable` | Property | `BOOL` | FB_CM_Base | Get 'Enabled'  status |
| `p_eAlarmState` | Property | `E_Alarm_Severity` | FB_CM_Base | Highest active alarm state |
| `p_itfAlarmCollector` | Property | `ITF_AlarmCollector` | FB_CM_Base | Status of the Alarm Collector |
| `p_sInstancePath` | Property | `T_MaxString` | FB_Base |  |

## Declaration

```st
FUNCTION_BLOCK CM_Encoder EXTENDS CM_Encoder_Base IMPLEMENTS ITF_CM_Encoder
VAR
// Config
	s_itfConfig							: ITF_CM_Encoder_Config := s_fbConfig;	// Configuration struct as an interface
	{attribute 'hide'}
	s_fbConfig							: FB_CM_Encoder_Config;

// Statistics
	s_itfStatistics						: ITF_CM_Base_Statistics := s_fbStatistics;
	{attribute 'hide'}
	s_fbStatistics						: FB_CM_Base_Statistics;

// Alarms
	s_itfAlarms							: ITF_CM_Encoder_Alarms := s_fbAlarms;
	{attribute 'hide'}
	s_fbAlarms							: FB_CM_Encoder_Alarms;

	s_fbHardware						: FB_CM_Encoder_Hardware;
END_VAR
```

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_itfConfig` | [ITF_CM_Encoder_Config](ITF_CM_Encoder_Config-%28ITF%29-GSBF_Common) | `s_fbConfig` | Configuration struct as an interface |
| `s_fbConfig` | [FB_CM_Encoder_Config](FB_CM_Encoder_Config-%28POU%29-GSBF_Common) | `` |  |
| `s_itfStatistics` | [ITF_CM_Base_Statistics](ITF_CM_Base_Statistics-%28ITF%29-GSBF_Common) | `s_fbStatistics` | Statistics |
| `s_fbStatistics` | [FB_CM_Base_Statistics](FB_CM_Base_Statistics-%28POU%29-GSBF_Common) | `` |  |
| `s_itfAlarms` | [ITF_CM_Encoder_Alarms](ITF_CM_Encoder_Alarms-%28ITF%29-GSBF_Common) | `s_fbAlarms` |  |
| `s_fbAlarms` | [FB_CM_Encoder_Alarms](FB_CM_Encoder_Alarms-%28POU%29-GSBF_Common) | `` |  |
| `s_fbHardware` | [FB_CM_Encoder_Hardware](FB_CM_Encoder_Hardware-%28POU%29-GSBF_Common) | `` |  |

## Methods

| Name | Returns |
| ---- | ------- |
| `_m_InitInterfaces` | `BOOL` |

## Properties

| Name | Type |
| ---- | ---- |
| `p_itfAlarms` | `ITF_CM_Encoder_Alarms` |
| `p_itfConfig` | `ITF_CM_Encoder_Config` |
| `p_itfHardware` | `ITF_CM_Encoder_Hardware` |
| `p_itfStatistics` | `ITF_CM_Base_Statistics` |
