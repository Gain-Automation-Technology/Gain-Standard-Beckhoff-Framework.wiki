
<div style="margin-bottom: 12px;">
	<a href="GBL-library" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

# 5 Auxiliary-GBL / Base-GBL (GBL)

## Implementation
📖 **Related POU:** [FB_Base](FB_Base-(POU)-GBL)
___
# Introduction
The FB_Base is the base function for every fb with a little complexity. The FB_Base provides:
- the standard basic structure of methods (_m_Init, m_Main)
- the instance path by string
___
# When to use this function
Use this function when creating a new FB which needs at least a little bit of structure.
___
# How to implement this function
When creating a fb (with a little more complexity) then extends this new fb with FB_Base
For example
```Pascal
FUNCTION_BLOCK FB_CM_Base EXTENDS FB_Base
```
___
# Block IO
No IO available.### Function Blocks
- [FB_Base](FB_Base-(POU)-GBL)
- [FB_BaseExt](FB_BaseExt-(POU)-GBL)

### Subfolders
- [5 Auxiliary-GBL / Base-GBL / Config (GBL)](5_Auxiliary-Base-_Config-GBL)

- [5 Auxiliary-GBL / Base-GBL / Statistics (GBL)](5_Auxiliary-Base-_Statistics-GBL)

