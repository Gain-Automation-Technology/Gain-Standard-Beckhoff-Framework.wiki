[Home](Home) · [GVLs](GVLs) · [GBL](GBL-library)

Source: [GBL/GVLs/GVL_Network.TcGVL](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/GVLs/GVL_Network.TcGVL)

# GVL_Network (GVL)

## Variables

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `g_nSLAVEADDR_ARR_SIZE` |`UINT`| `256` |  |
| `g_nLASTETHERCATFRAMESTATE` |`UINT`| `4` | Last number of DIAG frame state to monitor |
| `g_astExcludedSlaveAddresses` |`ARRAY[1..Param_Machine.c_nNrOfEthercatMasters] OF ARRAY[0..GVL_Network.g_nSLAVEADDR_ARR_SIZE] OF ST_ECAT_ExcludeSlaveAlarm`| `` |  |
| `g_asEcMasterNetId` |`ARRAY[1..Param_Machine.c_nNrOfEthercatMasters] OF T_AmsNetId`| `` |  |

