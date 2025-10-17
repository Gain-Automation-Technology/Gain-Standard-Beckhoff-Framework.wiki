[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Motor/CM_MotorVFD/CM_MotorVFD_Lenze_i5xx/_DUTs/FB_CM_MotorVFD_Lenze_i5xx_Config.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Motor/CM_MotorVFD/CM_MotorVFD_Lenze_i5xx/_DUTs/FB_CM_MotorVFD_Lenze_i5xx_Config.TcPOU)

# FB_CM_MotorVFD_Lenze_i5xx_Config (FUNCTION_BLOCK)

## Declaration

```st
FUNCTION_BLOCK FB_CM_MotorVFD_Lenze_i5xx_Config EXTENDS FB_CM_MotorVFD_Base_Config IMPLEMENTS ITF_CM_MotorVFD_Lenze_i5xx_Config
VAR
	// Digital inputs
	// n.a.
	
	// Digital outputs
	// n.a.
	
	// Alarms
	s_stCfgAlmDriveError				: ST_AlarmHandler_Config := (nIDnr := 1, stEventEntry := TC_EVENTS.ec_GBL_ControlModules.CM_MotorVFD_Lenze_i5xx_AlmDriveError);
	s_stCfgAlmDriveWarning				: ST_AlarmHandler_Config := (nIDnr := 2, stEventEntry := TC_EVENTS.ec_GBL_ControlModules.CM_MotorVFD_Lenze_i5xx_AlmDriveWarning);
	s_stCfgAlmCommFault					: ST_AlarmHandler_Config := (nIDnr := 3, stEventEntry := TC_EVENTS.ec_GBL_ControlModules.CM_MotorVFD_Lenze_i5xx_AlmCommFault);
	s_stCfgAlmSlaveStateFault			: ST_AlarmHandler_Config := (nIDnr := 4, stEventEntry := TC_EVENTS.ec_GBL_ControlModules.CM_MotorVFD_Lenze_i5xx_AlmSlaveStateFault);
	s_stCfgAlmDriveInitFault			: ST_AlarmHandler_Config := (nIDnr := 5, stEventEntry := TC_EVENTS.ec_GBL_ControlModules.CM_MotorVFD_Lenze_i5xx_AlmDriveInitFault);
	s_stCfgAlmParamReadFault			: ST_AlarmHandler_Config := (nIDnr := 6, stEventEntry := TC_EVENTS.ec_GBL_ControlModules.CM_MotorVFD_Lenze_i5xx_AlmParamReadFault);
	s_stCfgAlmParamWriteFault			: ST_AlarmHandler_Config := (nIDnr := 7, stEventEntry := TC_EVENTS.ec_GBL_ControlModules.CM_MotorVFD_Lenze_i5xx_AlmParamWriteFault);
	s_stCfgAlmParamRangeFault			: ST_AlarmHandler_Config := (nIDnr := 8, stEventEntry := TC_EVENTS.ec_GBL_ControlModules.CM_MotorVFD_Lenze_i5xx_AlmParamRangeFault);
	s_stCfgAlmDriveNotReady				: ST_AlarmHandler_Config := (nIDnr := 9, stEventEntry := TC_EVENTS.ec_GBL_ControlModules.CM_MotorVFD_Lenze_i5xx_AlmDriveNotReady);
	
	// Others
	s_fCfgvelocityScaling_RpmMax		: LREAL := 1500.0;
	s_fCfgvelocityScaling_RpmMin		: LREAL := 0.0;
	s_fCfgvelocityScaling_HmiMax		: LREAL := 100.0;
	s_fCfgvelocityScaling_HmiMin		: LREAL := 0.0;

	s_tmCfgDriveStartUpTime				: TIME := T#5S;	// Startup time for drive (Delay on Com Error)

	
	// Motor parameters (to be set in hw drive)						
	s_astCfgMotorParameter	: ARRAY[0..Param_Machine.c_nCmMotorVfdLenzeI5xx_NrOfMotorParams - 1] OF ST_CM_MotorVFD_Lenze_i5xx_Parameter := [
		(sName := 'Rated Power [kW]', fMinValue := 0.0, fMaxValue := 655.35, stCoE_Sdo := (nCode := 16#2C01, nSubcode := 6, nSize := 2), nScalingFactor := 100),
		(sName := 'Rated motor Speed (without gearbox)[rpm]', fMinValue := 50.0, fMaxValue := 50_000, stCoE_Sdo := (nCode := 16#2C01, nSubcode := 4, nSize := 2), nScalingFactor := 1),
		(sName := 'Rated Current [A]', fMinValue := 0.001, fMaxValue := 500.00, stCoE_Sdo := (nCode := 16#6075, nSubcode := 0, nSize := 4), nScalingFactor := 1000),
		(sName := 'Rated Voltage [V]', fMinValue := 0.0, fMaxValue := 65_535.0, stCoE_Sdo := (nCode := 16#2C01, nSubcode := 7, nSize := 2), nScalingFactor := 1),
		(sName := 'Rated Frequency [Hz]', fMinValue := 1.0, fMaxValue := 1_000.0, stCoE_Sdo := (nCode := 16#2C01, nSubcode := 5, nSize := 2), nScalingFactor := 10),
		(sName := 'Cosine Phi', fMinValue := 0.0, fMaxValue := 1.00, stCoE_Sdo := (nCode := 16#2C01, nSubcode := 8, nSize := 2), nScalingFactor := 100),
		(sName := 'Max motor speed (without gearbox)[rpm]', fMinValue := 0.0, fMaxValue := 480_000, stCoE_Sdo := (nCode := 16#6080, nSubcode := 0, nSize := 4), nScalingFactor := 1),
		(sName := 'Acceleration time [s]', fMinValue := 0.0, fMaxValue := 3600.0, stCoE_Sdo := (nCode := 16#2917, nSubcode := 0, nSize := 2), nScalingFactor := 10),
		(sName := 'Decceleration time [s]', fMinValue := 0.0, fMaxValue := 3600.0, stCoE_Sdo := (nCode := 16#2918, nSubcode := 0, nSize := 2), nScalingFactor := 10)];
	
	// Drive Parameters (to be set in hw drive)
	s_astCfgDriveParameters	: ARRAY[0..Param_Machine.c_nCmMotorVfdLenzeI5xx_NrOfDriveParams - 1] OF ST_CM_MotorVFD_Lenze_i5xx_CoE_ServiceDataObject := [
		(nCode := 16#2631,	nSubcode := 37,	nSize := 1, nData := 1),	// Network Enable
		(nCode := 16#2860,	nSubcode := 1,	nSize := 1, nData := 5), 	// Default Frequency setpoint (set to Network)
		(nCode := 16#2631,	nSubcode := 2,	nSize := 1, nData := 1), 	// Set drive enable to TRUE instead of connected to Digital input 1
		(nCode := 16#400E,	nSubcode := 1,	nSize := 1, nData := 1), 	// Configure Control word bit 0 as "Disable Inverter"
		(nCode := 16#400E,	nSubcode := 2,	nSize := 1, nData := 49)];	// Configure Control word bit 1 as "Release Holding Brake"

END_VAR
```

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_stCfgAlmDriveError` | `ST_AlarmHandler_Config` | `(nIDnr := 1, stEventEntry := TC_EVENTS.ec_GBL_ControlModules.CM_MotorVFD_Lenze_i5xx_AlmDriveError)` | n.a. |
| `s_stCfgAlmDriveWarning` | `ST_AlarmHandler_Config` | `(nIDnr := 2, stEventEntry := TC_EVENTS.ec_GBL_ControlModules.CM_MotorVFD_Lenze_i5xx_AlmDriveWarning)` |  |
| `s_stCfgAlmCommFault` | `ST_AlarmHandler_Config` | `(nIDnr := 3, stEventEntry := TC_EVENTS.ec_GBL_ControlModules.CM_MotorVFD_Lenze_i5xx_AlmCommFault)` |  |
| `s_stCfgAlmSlaveStateFault` | `ST_AlarmHandler_Config` | `(nIDnr := 4, stEventEntry := TC_EVENTS.ec_GBL_ControlModules.CM_MotorVFD_Lenze_i5xx_AlmSlaveStateFault)` |  |
| `s_stCfgAlmDriveInitFault` | `ST_AlarmHandler_Config` | `(nIDnr := 5, stEventEntry := TC_EVENTS.ec_GBL_ControlModules.CM_MotorVFD_Lenze_i5xx_AlmDriveInitFault)` |  |
| `s_stCfgAlmParamReadFault` | `ST_AlarmHandler_Config` | `(nIDnr := 6, stEventEntry := TC_EVENTS.ec_GBL_ControlModules.CM_MotorVFD_Lenze_i5xx_AlmParamReadFault)` |  |
| `s_stCfgAlmParamWriteFault` | `ST_AlarmHandler_Config` | `(nIDnr := 7, stEventEntry := TC_EVENTS.ec_GBL_ControlModules.CM_MotorVFD_Lenze_i5xx_AlmParamWriteFault)` |  |
| `s_stCfgAlmParamRangeFault` | `ST_AlarmHandler_Config` | `(nIDnr := 8, stEventEntry := TC_EVENTS.ec_GBL_ControlModules.CM_MotorVFD_Lenze_i5xx_AlmParamRangeFault)` |  |
| `s_stCfgAlmDriveNotReady` | `ST_AlarmHandler_Config` | `(nIDnr := 9, stEventEntry := TC_EVENTS.ec_GBL_ControlModules.CM_MotorVFD_Lenze_i5xx_AlmDriveNotReady)` |  |
| `s_fCfgvelocityScaling_RpmMax` | `LREAL` | `1500.0` | Others |
| `s_fCfgvelocityScaling_RpmMin` | `LREAL` | `0.0` |  |
| `s_fCfgvelocityScaling_HmiMax` | `LREAL` | `100.0` |  |
| `s_fCfgvelocityScaling_HmiMin` | `LREAL` | `0.0` |  |
| `s_tmCfgDriveStartUpTime` | `TIME` | `T#5S` | Startup time for drive (Delay on Com Error) |

## Properties

| Name | Type |
| ---- | ---- |
| `p_fCfgvelocityScaling_HmiMax` | `LREAL` |
| `p_fCfgvelocityScaling_HmiMin` | `LREAL` |
| `p_fCfgvelocityScaling_RpmMax` | `LREAL` |
| `p_fCfgvelocityScaling_RpmMin` | `LREAL` |
| `p_rastCfgDriveParameters` | `REFERENCE TO ARRAY[0..Param_Machine.c_nCmMotorVfdLenzeI5xx_NrOfDriveParams - 1] OF ST_CM_MotorVFD_Lenze_i5xx_CoE_ServiceDataObject` |
| `p_rastCfgMotorParameter` | `REFERENCE TO ARRAY[0..Param_Machine.c_nCmMotorVfdLenzeI5xx_NrOfMotorParams - 1] OF ST_CM_MotorVFD_Lenze_i5xx_Parameter` |
| `p_rstCfgAlmCommFault` | `REFERENCE TO ST_AlarmHandler_Config` |
| `p_rstCfgAlmDriveError` | `REFERENCE TO ST_AlarmHandler_Config` |
| `p_rstCfgAlmDriveInitFault` | `REFERENCE TO ST_AlarmHandler_Config` |
| `p_rstCfgAlmDriveNotReady` | `REFERENCE TO ST_AlarmHandler_Config` |
| `p_rstCfgAlmDriveWarning` | `REFERENCE TO ST_AlarmHandler_Config` |
| `p_rstCfgAlmParamRangeFault` | `REFERENCE TO ST_AlarmHandler_Config` |
| `p_rstCfgAlmParamReadFault` | `REFERENCE TO ST_AlarmHandler_Config` |
| `p_rstCfgAlmParamWriteFault` | `REFERENCE TO ST_AlarmHandler_Config` |
| `p_rstCfgAlmSlaveStateFault` | `REFERENCE TO ST_AlarmHandler_Config` |
| `p_tmCfgDriveStartUpTime` | `TIME` |
