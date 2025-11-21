[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

# F_tmTaskCycleTimeLong (FUNCTION)

Source: [GSBF_Common/POUs/5_Auxiliary/F_tmTaskCycleTimeLong.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/F_tmTaskCycleTimeLong.TcPOU)

## Description

Reads the task cycle time from TwinCat system info and scales and converts it to time type. 
Returns the actual cycle time of the current task.

## Declaration

```st
(* Reads the task cycle time from TwinCat system info and scales and converts it to time type. 
Returns the actual cycle time of the current task. *)
FUNCTION F_tmTaskCycleTimeLong : LTIME
VAR
	s_fbCurTaskIndex	: GETCURTASKINDEX;		//Internal variables
	s_nTaskIndex		: BYTE;					//Task index number (1..4)
END_VAR
```

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_fbCurTaskIndex` | `GETCURTASKINDEX` | `` | Internal variables |
| `s_nTaskIndex` | `BYTE` | `` | Task index number (1..4) |
