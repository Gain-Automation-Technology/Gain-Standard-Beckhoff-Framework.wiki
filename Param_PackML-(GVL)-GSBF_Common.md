
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [GVLs](GVLs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/PARAMs/Param_PackML.TcGVL](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/PARAMs/Param_PackML.TcGVL)

# Param_PackML (GVL)

## 🏗️ Parameter Structure

```mermaid
classDiagram
    class Param_PackML {
        <<GVL Parameters>>
        INT c_nMaxNrOfChildrenPerParent = 20
        INT c_nMaxNrOfChildren = 20
        UINT c_nNrOfSubStates_Starting = 1
        UINT c_nNrOfSubStates_Holding = 1
        UINT c_nNrOfSubStates_Unholding = 1
        UINT c_nNrOfSubStates_Suspending = 1
        UINT c_nNrOfSubStates_Unsuspending = 1
        UINT c_nNrOfSubStates_Completing = 1
        UINT c_nNrOfSubStates_Stopping = 1
        UINT c_nNrOfSubStates_Resetting = 1
        UINT c_nNrOfSubStates_Aborting = 1
        UINT c_nNrOfSubStates_Clearing = 1
    }

    %% Styling
    classDef paramClass fill:#e1f5fe,stroke:#01579b,stroke-width:2px
    class Param_PackML:::paramClass
```

## 🌐 Variables


| Name | Type | Init | Description | Used By |
| ---- | ---- | ---- | ----------- | ------- |
| `c_nMaxNrOfChildrenPerParent` |`INT`| `20` | Maximum number of children for a module (Excluding grandchildren). |FB_PackML|
| `c_nMaxNrOfChildren` |`INT`| `20` | Maximum number of children for a PackML Status Manager (Including grandchildren) |FB_PackML_StatusManager|
| `c_nNrOfSubStates_Starting` |`UINT`| `1` | Number of sub states of the 'Starting' state. 0 is no synchronization between parent and child, 1 is synchronization, 2 and higher used n substates |FB_PackML, F_PackML_GetNrOfSubStates|
| `c_nNrOfSubStates_Holding` |`UINT`| `1` | Number of sub states of the 'Holding' state. 0 is no synchronization between parent and child, 1 is synchronization, 2 and higher used n substates |FB_PackML, F_PackML_GetNrOfSubStates|
| `c_nNrOfSubStates_Unholding` |`UINT`| `1` | Number of sub states of the 'Unholding' state. 0 is no synchronization between parent and child, 1 is synchronization, 2 and higher used n substates |FB_PackML, F_PackML_GetNrOfSubStates|
| `c_nNrOfSubStates_Suspending` |`UINT`| `1` | Number of sub states of the 'Suspending' state. 0 is no synchronization between parent and child, 1 is synchronization, 2 and higher used n substates |FB_PackML, F_PackML_GetNrOfSubStates|
| `c_nNrOfSubStates_Unsuspending` |`UINT`| `1` | Number of sub states of the 'Unsuspending' state. 0 is no synchronization between parent and child, 1 is synchronization, 2 and higher used n substates |FB_PackML, F_PackML_GetNrOfSubStates|
| `c_nNrOfSubStates_Completing` |`UINT`| `1` | Number of sub states of the 'Completing' state. 0 is no synchronization between parent and child, 1 is synchronization, 2 and higher used n substates |FB_PackML, F_PackML_GetNrOfSubStates|
| `c_nNrOfSubStates_Stopping` |`UINT`| `1` | Number of sub states of the 'Stopping' state. 0 is no synchronization between parent and child, 1 is synchronization, 2 and higher used n substates |FB_PackML, F_PackML_GetNrOfSubStates|
| `c_nNrOfSubStates_Resetting` |`UINT`| `1` | Number of sub states of the 'Resetting' state. 0 is no synchronization between parent and child, 1 is synchronization, 2 and higher used n substates |FB_PackML, F_PackML_GetNrOfSubStates|
| `c_nNrOfSubStates_Aborting` |`UINT`| `1` | Number of sub states of the 'Aborting' state. 0 is no synchronization between parent and child, 1 is synchronization, 2 and higher used n substates |FB_PackML, F_PackML_GetNrOfSubStates|
| `c_nNrOfSubStates_Clearing` |`UINT`| `1` | Number of sub states of the 'Clearing' state. 0 is no synchronization between parent and child, 1 is synchronization, 2 and higher used n substates |FB_PackML, F_PackML_GetNrOfSubStates|

