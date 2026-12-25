# Command tables

A script made this list from the `.komand` files: 56 entries.
Do not edit by hand.


## `E5515C/E5515C.komand` — E5515C


### set (7)

| Command | SCPI | Argument | Unverified |
|---|---|---|---|
| `Set_Ese` | `*ESE <value>` |  | yes |
| `Set_Sre` | `*SRE <value>` |  | yes |
| `Set_Speech_Echo_State` | `CALL:AUDio:SPEech:ECHO:STATe <value>` |  | yes |
| `Set_Call_Band` | `CALL:BAND <value>` |  | yes |
| `Set_Call_Channel` | `CALL:CHANnel <value>` |  | yes |
| `Set_Cell_Power` | `CALL:POWer <value>` |  | yes |
| `Set_Display_Update` | `SYSTem:DISPlay:UPDate <value>` |  | yes |

### do (5)

| Command | SCPI | Argument | Unverified |
|---|---|---|---|
| `Clear_Status` | `*CLS` |  | yes |
| `Reset` | `*RST` |  | yes |
| `Wait_To_Continue` | `*WAI` |  | yes |
| `End_Call` | `CALL:END` |  | yes |
| `Connect_Call` | `CALL:PCONnection` |  | yes |

### rig (2)

| Command | SCPI | Argument | Unverified |
|---|---|---|---|
| `Configure_Audio_Loopback` | `:CALL:AUDio:SPEech:ECHO:STATe <state>;:CALL:AUDio:SPEech:ECHO:DELay <delay>` |  | yes |
| `Configure_Cell` | `:CALL:BAND <band>;:CALL:CHANnel <channel>;:CALL:POWer <power>` |  | yes |

### nab (22)

| Command | SCPI | Argument | Unverified |
|---|---|---|---|
| `Get_Idn` | `*IDN?` |  | yes |
| `Get_Opc` | `*OPC?` |  | yes |
| `Get_Status_Byte` | `*STB?` |  | yes |
| `Get_Speech_Echo_State` | `CALL:AUDio:SPEech:ECHO:STATe?` |  | yes |
| `Get_Call_Band` | `CALL:BAND?` |  | yes |
| `Get_Call_Channel` | `CALL:CHANnel?` |  | yes |
| `Get_Connection_State` | `CALL:PCONnection:STATe?` |  | yes |
| `Get_Cell_Power` | `CALL:POWer?` |  | yes |
| `Get_Call_Status` | `CALL:STATUS?` |  | yes |
| `Get_Distortion` | `MEASure:AFANalyzer:DISTortion?` |  | yes |
| `Get_Audio_Frequency` | `MEASure:AFANalyzer:FREQuency?` |  | yes |
| `Get_Sinad` | `MEASure:AFANalyzer:SINAd?` |  | yes |
| `Get_Audio_Ac_Voltage` | `MEASure:AFANalyzer:VOLTage:AC?` |  | yes |
| `Get_Audio_Dc_Voltage` | `MEASure:AFANalyzer:VOLTage:DC?` |  | yes |
| `Get_Ber` | `MEASure:BER?` |  | yes |
| `Get_Evm` | `MEASure:EVM?` |  | yes |
| `Get_Fer` | `MEASure:FER?` |  | yes |
| `Get_Frequency_Error` | `MEASure:FERRor?` |  | yes |
| `Get_Occupied_Bandwidth` | `MEASure:OBWidth?` |  | yes |
| `Get_Tx_Power` | `MEASure:TXPower?` |  | yes |
| `Get_Display_Update` | `SYSTem:DISPlay:UPDate?` |  | yes |
| `Get_System_Error` | `SYSTem:ERRor?` |  | yes |

## `Virtual_TestSet/Virtual_TestSet.komand` — Virtual_TestSet


### set (3)

| Command | SCPI | Argument | Unverified |
|---|---|---|---|
| `Set_Audio_Freq` | `SOURce:AUDio:FREQuency <value>` |  |  |
| `Set_Audio_Level` | `SOURce:AUDio:LEVel <value>` |  |  |
| `Set_Rf_Power` | `SOURce:RF:POWer <value>` |  |  |

### do (6)

| Command | SCPI | Argument | Unverified |
|---|---|---|---|
| `Clear_Status` | `*CLS` |  |  |
| `Operation_Complete` | `*OPC` |  |  |
| `Reset` | `*RST` |  |  |
| `Wait_To_Continue` | `*WAI` |  |  |
| `End_Call` | `CALL:END` |  |  |
| `Connect_Call` | `CALL:PCONnection` |  |  |

### rig (1)

| Command | SCPI | Argument | Unverified |
|---|---|---|---|
| `Configure_Audio_Test` | `SOURce:AUDio:FREQuency <freq>;:SOURce:AUDio:LEVel <level>` |  |  |

### nab (10)

| Command | SCPI | Argument | Unverified |
|---|---|---|---|
| `Get_Idn` | `*IDN?` |  |  |
| `Get_Opc` | `*OPC?` |  |  |
| `Get_Call_Status` | `CALL:STATUS?` |  |  |
| `Get_Sinad` | `MEASure:AFANalyzer:SINAd?` |  |  |
| `Get_Audio_Level` | `MEASure:AUDio:LEVel?` |  |  |
| `Get_Thd` | `MEASure:AUDio:THD?` |  |  |
| `Get_Ber` | `MEASure:BER?` |  |  |
| `Get_Evm` | `MEASure:EVM?` |  |  |
| `Get_Rf_Power` | `MEASure:RF:POWer?` |  |  |
| `Get_Audio_Freq` | `SOURce:AUDio:FREQuency?` |  |  |
