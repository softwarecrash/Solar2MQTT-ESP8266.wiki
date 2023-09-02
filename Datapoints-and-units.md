# List of avaible Data
| Datapoint | Unit | Description |
|-----------|------|--------------|
| AC_in_Voltage | V | |
| AC_in_Frequenz | Hz |
| AC_out_Voltage | V |
| AC_out_Frequenz | Hz |
| AC_out_VA | VA |
| AC_out_Watt | W |
| AC_out_percent | % |
| Inverter_Bus_Voltage | V |
| Battery_Voltage | V |
| Battery_Charge_Current | A |
| Battery_Percent | % |
| Inverter_Bus_Temperature | C° |
| PV_Input_Current | A |
| PV_Input_Voltage | V |
| Battery_SCC_Volt | V |
| Battery_Discharge_Current | A |
| Status_Flag | bool |
| Battery_voltage_offset_fans_on | Bool |  |
| EEPROM_Version | String |
| PV_Charging_Power | W |
| Device_Status | String |
| Solar_feed_to_Grid_status | String |
| Country | String |
| Solar_feed_to_grid_power | String |

    "PV2_Input_Current",  // BBB.B
    "PV2_Input_Voltage",  // CCC.C
    "PV2_Charging_Power", // DDDD

Protocol_ID

Inverter_Operation_Mode

Device_Model

PV_total_Generated_energy

        "AC_in_Voltage",             // BBB.B
        "AC_in_Frequenz",            // CC.C
        "AC_out_Voltage",            // DDD.D
        "AC_out_Frequenz",           // EE.E
        "AC_out_VA",                 // FFFF
        "AC_out_percent",            // GGG
        "Battery_Voltage",           // HH.H
        "Battery_Percent",           // III
        "Battery_Charge_Current",    // JJJ
        "Battery_Discharge_Current", // KKK
        "PV_Input_Voltage",          // LLL
        "PV_Input_Current",          // MM.M
        "PV_Charging_Power",         // NNNN
        "PV_generation_day",         // OOOOOO
        "PV_generation_sum",         // PPPPPP
        "Inverter_Operation_Mode",   // Q
        "Warning_Code",              // KK
        "Fault_code",                // SS

    "Time_until_absorb_charge",
    "Time_until_float_charge",
    "",
    "Tracker_temperature",
    "Inverter_temperature",
    "Battery_temperature",
    "Transformer_temperature",
    "",
    "",
    "",
    "Fan_speed",
    "",
    "Inverter_charge_state",