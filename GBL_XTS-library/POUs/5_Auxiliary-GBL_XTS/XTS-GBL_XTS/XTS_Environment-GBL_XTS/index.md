
<div style="margin-bottom: 12px;">
	<a href="../" style="text-decoration:none;">⬅️ Back to GBL_XTS Library</a>
</div>

# 5 Auxiliary-GBL XTS / XTS-GBL XTS / XTS Environment-GBL XTS (GBL_XTS)

## Implementation
📖 **Related POU:** [FB_XTS_Environment](FB_XTS_Environment-(POU)-GBL_XTS)
___
# Introduction
With the XTS linear transport system, Beckhoff offers a proven drive solution in which magnetically driven movers move along a travel path of fully integrated motor modules. 
An Industrial PC with the TwinCAT automation software enables the independent control of the movers with individual motion profiles. 
This results in many system-related benefits: 
The transport system is ready for operation immediately after assembly, as power electronics and displacement measurement are included in the XTS motor modules and the movers are completely passive. Due to different geometries of the motor modules, both an open and a closed travel path can be created and the machine footprint can be reduced by individual track layouts. 
The XTS not only replaces conventional conveyor belts, but also enables an innovative design of the entire machine. With the flexible motion profiles, simple to highly complex processes can be realized and the entire manufacturing process can thus be optimized.

This implementation-documentation is an &#39;AddOn&#39; of the [Motion](4_Control_Modules-Motion-GBL) wiki-page.

Implement this function when XTS functionallity is needed.

___
# How to implement this function
## Declaration and Call
Declare this addon-function in an EM below the axis declaration (See [How to build an Equipment Module](How-to-build-an-Equipment-Module) for more info.)
Recommended place for this fuctionblock is an equipment named like &#39;EM_Utilities&#39;.

Declaration example XTS_Environment:
```Pascal
	// XTS environment
	s_fbXtsEnvironment 			: FB_XTS_Environment;
	
```

Call of XTS_Evvironment:
```Pascal
s_fbXtsEnvironment(
	i_bReqEnable					:= i_bReqEnable, 
	i_bReqReset						:= i_bReqReset, 
	i_itfAlarmCollector_Parent		:= s_fbAlarmCollector, 
	i_stConfig						:= s_stConfig.stXTS_Environment, 
	q_stStaAlarms_CollectedAction	=&gt; );
```


## Use of methods
See [Motion - Use of methods](4_Control_Modules-Motion#Use_of_methods-GBL).### Function Blocks
- [FB_XTS_Environment](FB_XTS_Environment-(POU)-GBL_XTS)

