
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [Data Types](all-Data-Types) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/1_Management_Layer/AlarmManagement/_DUTs/E_Alarm_Severity.TcDUT](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/1_Management_Layer/AlarmManagement/_DUTs/E_Alarm_Severity.TcDUT)

# E_Alarm_Severity (ENUM)

## Structure

```mermaid
classDiagram
    class E_Alarm_Severity {
        <<enumeration>>
        None = 0
        Verbose = Param_Alarms.c_nVerboseStart
        Info = Param_Alarms.c_nInfoStart
        Warning = Param_Alarms.c_nWarningStart
        Error = Param_Alarms.c_nErrorStart
        Critical = Param_Alarms.c_nCriticalStart
    }

    %% Styling
    classDef enumClass fill:#fff2cc,stroke:#d6b656,stroke-width:2px
    class E_Alarm_Severity enumClass
```

## Members

| Name | Type | Init | 			Description			 |
| ---- | ---- | ---- | ----------- |
| `None` |``| `0` |  |
| `Verbose` |``| `Param_Alarms.c_nVerboseStart` |  |
| `Info` |``| `Param_Alarms.c_nInfoStart` |  |
| `Warning` |``| `Param_Alarms.c_nWarningStart` |  |
| `Error` |``| `Param_Alarms.c_nErrorStart` |  |
| `Critical` |``| `Param_Alarms.c_nCriticalStart` |  |

## Declaration

```st
(* Enumeration used to qualify a HMI action to a specific alarm *)
{attribute 'qualified_only'}
{attribute 'to_string'}
TYPE E_Alarm_Severity :
	(
		None			:= 0,
		Verbose			:= Param_Alarms.c_nVerboseStart,
		Info			:= Param_Alarms.c_nInfoStart,
		Warning			:= Param_Alarms.c_nWarningStart,
		Error			:= Param_Alarms.c_nErrorStart,
		Critical		:= Param_Alarms.c_nCriticalStart
	)
UINT;
END_TYPE
```

