[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/F_tmTaskCycleTime.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/F_tmTaskCycleTime.TcPOU)

# F_tmTaskCycleTime (FUNCTION)

## Class Diagram

```mermaid
classDiagram
    class F_tmTaskCycleTime {
    }
```

## Total Members Overview

| Name | Type | Member Type | Description |
| ---- | ---- | ----------- | ----------- |

## Description

Reads the task cycle time from TwinCat system info and scales and converts it to time type. 
Returns the actual cycle time of the current task.

## Declaration

```st
(* Reads the task cycle time from TwinCat system info and scales and converts it to time type. 
Returns the actual cycle time of the current task. *)
FUNCTION F_tmTaskCycleTime : TIME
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
