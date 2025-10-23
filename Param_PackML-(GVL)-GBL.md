
<div style="margin-bottom: 12px;">
	<a href="GBL-library" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

[Home](Home) · [GVLs](GVLs) · [GBL](GBL-library)

Source: [GBL/PARAMs/Param_PackML.TcGVL](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/PARAMs/Param_PackML.TcGVL)

# Param_PackML (GVL)

## Parameter Structure

```mermaid
classDiagram
    class Param_PackML {
        &amp;lt;&amp;lt;GVL Parameters&amp;gt;&amp;gt;
        INT c_nMaxNrOfChildrenPerParent = 5
        INT c_nMaxNrOfChildren = 20
        UINT c_nNrOfSubStates_Starting = 0
        UINT c_nNrOfSubStates_Holding = 0
        UINT c_nNrOfSubStates_Unholding = 0
        UINT c_nNrOfSubStates_Suspending = 0
        UINT c_nNrOfSubStates_Unsuspending = 0
        UINT c_nNrOfSubStates_Completing = 0
        UINT c_nNrOfSubStates_Stopping = 0
        UINT c_nNrOfSubStates_Resetting = 0
        UINT c_nNrOfSubStates_Aborting = 0
        UINT c_nNrOfSubStates_Clearing = 0
    }

    %% Styling
    classDef paramClass fill:#e1f5fe,stroke:#01579b,stroke-width:2px
    class Param_PackML paramClass
```

## Variables


| Name | Type | Init | Description | Used By |
| ---- | ---- | ---- | ----------- | ------- |
| `c_nMaxNrOfChildrenPerParent` |`INT`| `5` | Maximum number of children for a module (Excluding grandchildren). |FB_PackML|
| `c_nMaxNrOfChildren` |`INT`| `20` | Maximum number of children for a PackML Status Manager (Including grandchildren) |FB_PackML_StatusManager|
| `c_nNrOfSubStates_Starting` |`UINT`| `0` | Number of sub states of the &#39;Starting&#39; state |-|
| `c_nNrOfSubStates_Holding` |`UINT`| `0` | Number of sub states of the &#39;Holding&#39; state |-|
| `c_nNrOfSubStates_Unholding` |`UINT`| `0` | Number of sub states of the &#39;Unholding&#39; state |-|
| `c_nNrOfSubStates_Suspending` |`UINT`| `0` | Number of sub states of the &#39;Suspending&#39; state |-|
| `c_nNrOfSubStates_Unsuspending` |`UINT`| `0` | Number of sub states of the &#39;Unsuspending&#39; state |-|
| `c_nNrOfSubStates_Completing` |`UINT`| `0` | Number of sub states of the &#39;Completing&#39; state |-|
| `c_nNrOfSubStates_Stopping` |`UINT`| `0` | Number of sub states of the &#39;Stopping&#39; state |-|
| `c_nNrOfSubStates_Resetting` |`UINT`| `0` | Number of sub states of the &#39;Resetting&#39; state |-|
| `c_nNrOfSubStates_Aborting` |`UINT`| `0` | Number of sub states of the &#39;Aborting&#39; state |-|
| `c_nNrOfSubStates_Clearing` |`UINT`| `0` | Number of sub states of the &#39;Clearing&#39; state |-|

