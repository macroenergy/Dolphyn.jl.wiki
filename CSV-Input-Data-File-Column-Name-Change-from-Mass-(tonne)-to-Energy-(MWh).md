The following shows the CSV data file column name changes from each example case. You may click the links below to go directly to that example.  If it is empty under the heading "Current Column Name", then there is no change to that column name. Generally the column name that contains "tonne" gets to change to "MW" or "MWh", i.e., from "Inv_Cost_Energy_p_tonne_yr" to "Inv_Cost_Energy_p_MWh_yr.

[OneZone](#table-1-onezonehsc_g2pcsv)

[ThreeZones](#table-6-threezoneshsc_g2pcsv)

[ThreeZones/Liquid](#table-11-threezones_liquidhsc_g2pcsv)

[NorthSea_2030](#table-17-northsea_2030hsc_g2pcsv)

[Eastern US CSC/ThreeZones](#table-21-eastern_us_cscthreezoneshsc_g2pcsv)

#### Table 1: OneZone/HSC_G2P.csv
| Previous Column Name | Current Column Name|
| --------- | -----------|
|H2_Resource
|Zone
|Commit
|New_Build
|etaG2P_MWh_p_tonne|etaG2P
|Inv_Cost_p_MW_p_yr
|Fixed_OM_p_MW_yr
|Var_OM_Cost_p_MWh
|Max_Cap_MW
|Min_Cap_MW
|Existing_Cap_MW
|Cap_Size_MW
|Ramp_Up_Percentage
|Ramp_Down_Percentage
|G2P_min_output
|Start_Cost_per_MW
|Up_Time
|Down_Time

#### Table 2: OneZone/HSC_generation.csv 
| Previous Column Name | Current Column Name
| --------- | -------------
|H2_Resource
|Zone
|H2_FLEX
|H2_GEN_TYPE
|H2_Electrolyzer
|H2_STOR
|LDS
|New_Build
|Blue_H2
|Grey_H2
|etaP2G_MWh_p_tonne|etaP2G
|etaFuel_MMBtu_p_tonne|etaFuel_MMBtu_p_MWh
|Inv_Cost_Energy_p_tonne_yr|Inv_Cost_Energy_p_MWh_yr
|Inv_Cost_p_tonne_p_hr_yr|Inv_Cost_p_MWh_yr
|Inv_Cost_Charge_p_tonne_p_hr_yr|Inv_Cost_Charge_p_MWh_yr
|Fixed_OM_Cost_p_tonne_p_hr_yr|Fixed_OM_Cost_p_MWh_yr
|Fixed_OM_Cost_Charge_p_tonne_p_hr_yr|Fixed_OM_Cost_Charge_p_MWh_yr
|Fixed_OM_Cost_Energy_p_tonne_yr|Fixed_OM_Cost_Energy_p_MWh_yr
|Var_OM_Cost_p_tonne|Var_OM_Cost_p_MWh
|Var_OM_Cost_Charge_p_tonne|Var_OM_Cost_Charge_p_MWh
|Fuel
|Max_Cap_tonne_p_hr|Max_Cap_MWh
|Min_Cap_tonne_p_hr|Min_Cap_MWh
|Max_Charge_Cap_tonne_p_hr|Max_Charge_Cap_MWh
|Min_Charge_Cap_tonne_p_hr|Min_Charge_Cap_MWh
|Max_Energy_Cap_tonne|Max_Energy_Cap_MWh
|Min_Energy_Cap_tonne|Min_Energy_Cap_MWh
|Existing_Cap_tonne_p_hr|Existing_Cap_MWh
|Existing_Charge_Cap_tonne_p_hr|Existing_Charge_Cap_MWh
|Existing_Energy_Cap_tonne|Existing_Energy_Cap_MWh
|Cap_Size_tonne_p_hr|Cap_Size_MWh
|Ramp_Up_Percentage
|Ramp_Down_Percentage
|H2Gen_min_output
|H2Stor_min_level
|H2Stor_max_level
|H2Stor_self_discharge_rate_p_hour
|H2Stor_Charge_MWh_p_tonne|H2Stor_Charge
|H2Stor_Charge_MMBtu_p_tonne|H2Stor_Charge_MMBtu_p_MWh
|H2Stor_eff_charge
|H2Stor_eff_discharge
|Start_Cost_per_tonne_p_hr|Start_Cost_per_MW_p_hr
|Up_Time
|Down_Time
|Flexible_Demand_Energy_Eff
|Max_Flexible_Demand_Delay
|Max_Flexible_Demand_Advance
|CCS_Rate


#### Table 3: OneZone/HSC_load_data.csv
| Previous Column Name | Current Column Name
| ---------- | -----------
|Voll
|Demand_Segment
|Cost_of_Demand_Curtailment_per_Tonne
|Max_Demand_Curtailment
|Rep_Periods
|Timesteps_per_Rep_Period
|Sub_Weights
|Time_Index
|Load_H2_tonne_per_hr_z1
Columns from tonne to MW:
|Cost_of_Demand_Curtailment_per_Tonne|Cost_of_Demand_Curtailment_p_MWh
|Load_H2_tonne_per_hr_z1|Load_H2_MW_z1

#### Table 4: OneZone/HSC_pipelines.csv
| Previous Column Name | Current Column Name
| ---- | -----
|H2_Pipelines
|z1
|Max_No_Pipe
|Existing_No_Pipe
|Max_Flow_Tonne_p_Hr_Per_Pipe|Max_Flow_MW_p_Hr_Per_Pipe
|H2Pipe_Inv_Cost_per_mile_yr
|Pipe_length_miles
|H2PipeCap_tonne_per_mile|H2PipeCap_MW_per_mile
|Min_pipecap_stor_frac
|len_bw_comp_mile
|BoosterCompCapex_per_tonne_p_hr_yr|BoosterCompCapex_p_MWh_yr
|BoosterCompEnergy_MWh_per_tonne|BoosterCompEnergy
|H2PipeCompCapex
|H2PipeCompEnergy

#### Table 5: OneZone/HSC_trucks.csv
| Previous Column Name | Current Column Name|
| ------| ---------
|H2TruckType
|LDS
|New_Build
|Existing_Number
|Inv_Cost_p_unit_p_yr
|Existing_Energy_Cap_tonne_z1|Existing_Energy_Cap_MW_z1
|Existing_Energy_Cap_tonne_z2|Existing_Energy_Cap_MW_z2
|Existing_Energy_Cap_tonne_z3|Existing_Energy_Cap_MW_z3
|Existing_Energy_Cap_tonne_z4|Existing_Energy_Cap_MW_z4
|Existing_Energy_Cap_tonne_z5|Existing_Energy_Cap_MW_z5
|Existing_Energy_Cap_tonne_z6|Existing_Energy_Cap_MW_z6
|Existing_Energy_Cap_tonne_z7|Existing_Energy_Cap_MW_z7
|TruckCap_tonne_per_unit|TruckCap_MW_per_unit
|Inv_Cost_Energy_p_tonne_yr|Inv_Cost_Energy_p_MWh_yr
|Fixed_OM_Cost_Energy_p_tonne_yr|Fixed_OM_Cost_Energy_p_MWh_yr
|H2TruckCompressionEnergy
|H2TruckCompressionUnitOpex
|Max_Energy_Cap_tonne|Max_Energy_Cap_MWh
|Min_Energy_Cap_tonne|Min_Energy_Cap_MWh
|Full_weight_tonne_per_unit
|Empty_weight_tonne_per_unit
|AvgTruckSpeed_mile_per_hour
|H2TruckUnitOpex_per_mile_full
|H2TruckUnitOpex_per_mile_empty
|H2TLoss_per_mile
|H2TLoss_per_mile_1
|lifetime
|Fuel
|Fuel_MMBTU_per_mile
|Power_MW_per_mile
|H2_tonne_per_mile|H2_MW_per_mile


#### Table 6: ThreeZones/HSC_g2p.csv
| Previous Column Name | Current Column Name
| -------| --------------
|H2_Resource
|Zone
|Commit
|New_Build
|etaG2P_MWh_p_tonne
|Inv_Cost_p_MW_p_yr
|Fixed_OM_p_MW_yr
|Var_OM_Cost_p_MWh
|Max_Cap_MW
|Min_Cap_MW
|Existing_Cap_MW
|Cap_Size_MW
|Ramp_Up_Percentage
|Ramp_Down_Percentage
|G2P_min_output
|Start_Cost_per_MW
|Up_Time
|Down_Time
Columns from tonne to MW:
|etaG2P_MWh_p_tonne|etaG2P

#### Table 7: ThreeZones/HSC_generation.csv
| Previous Column Name | Current Column Name
| ------ | ---------------
|H2_Resource
|Zone
|H2_FLEX
|H2_GEN_TYPE
|H2_STOR
|LDS
|New_Build
|Blue_H2
|Grey_H2
|etaP2G_MWh_p_tonne|etaP2G
|etaFuel_MMBtu_p_tonne|etaFuel_MMBtu_p_MWh
|Inv_Cost_p_tonne_p_hr_yr|Inv_Cost_p_MWh_yr
|Inv_Cost_Charge_p_tonne_p_hr_yr|Inv_Cost_Charge_p_MWh_yr
|Inv_Cost_Energy_p_tonne_yr|Inv_Cost_Energy_p_MWh_yr
|Fixed_OM_Cost_p_tonne_p_hr_yr|Fixed_OM_Cost_p_MWh_yr
|Fixed_OM_Cost_Charge_p_tonne_p_hr_yr|Fixed_OM_Cost_Charge_p_MWh_yr
|Fixed_OM_Cost_Energy_p_tonne_yr|Fixed_OM_Cost_Energy_p_MWh_yr
|Var_OM_Cost_p_tonne|Var_OM_Cost_p_MWh
|Var_OM_Cost_Charge_p_tonne|Var_OM_Cost_Charge_p_MWh
|Fuel
|Max_Cap_tonne_p_hr|Max_Cap_MWh
|Min_Cap_tonne_p_hr|Min_Cap_MWh
|Max_Charge_Cap_tonne_p_hr|Max_Charge_Cap_MWh
|Min_Charge_Cap_tonne_p_hr|Min_Charge_Cap_MWh
|Max_Energy_Cap_tonne|Max_Energy_Cap_MWh
|Min_Energy_Cap_tonne|Min_Energy_Cap_MWh
|Existing_Cap_tonne_p_hr|Existing_Cap_MWh
|Existing_Charge_Cap_tonne_p_hr|Existing_Charge_Cap_MWh
|Existing_Energy_Cap_tonne|Existing_Energy_Cap_MWh
|Cap_Size_tonne_p_hr
|Cap_Size_tonne_p_hr|Cap_Size_MWh
|Ramp_Up_Percentage
|Ramp_Down_Percentage
|H2Gen_min_output
|H2Stor_min_level
|H2Stor_max_level
|H2Stor_self_discharge_rate_p_hour
|H2Stor_Charge_MWh_p_tonne|H2Stor_Charge
|H2Stor_Charge_MMBtu_p_tonne|H2Stor_Charge_MMBtu_p_MWh
|H2Stor_eff_charge
|H2Stor_eff_discharge
|Start_Cost_per_tonne_p_hr|Start_Cost_per_MW_p_hr
|Up_Time
|Down_Time
|Flexible_Demand_Energy_Eff
|Max_Flexible_Demand_Delay
|Max_Flexible_Demand_Advance
|CCS_Rate

#### Table 8: ThreeZones/HSC_load_data.csv
| Previous Column Name | Current Column Name
| ------- | -------
|Voll
|Demand_Segment
|Cost_of_Demand_Curtailment_per_Tonne|Cost_of_Demand_Curtailment_p_MWh
|Max_Demand_Curtailment
|Rep_Periods
|Timesteps_per_Rep_Period
|Sub_Weights
|Time_Index
|Load_H2_tonne_per_hr_z1|Load_H2_MW_z1
|Load_H2_tonne_per_hr_z2|Load_H2_MW_z2
|Load_H2_tonne_per_hr_z3|Load_H2_MW_z3

#### Table 9: ThreeZones/HSC_pipelines.csv
| Previous Column Name | Current Column Name
| ------ | -------
|H2_Pipelines
|z1
|z2
|z3
|Max_No_Pipe
|Existing_No_Pipe
|Max_Flow_Tonne_p_Hr_Per_Pipe
|H2Pipe_Inv_Cost_per_mile_yr
|Pipe_length_miles
|H2PipeCap_tonne_per_mile
|Min_pipecap_stor_frac
|len_bw_comp_mile
|BoosterCompCapex_per_tonne_p_hr_yr
|BoosterCompEnergy_MWh_per_tonne
|H2PipeCompCapex
|H2PipeCompEnergy
Columns from tonne to MW:
|BoosterCompEnergy_MWh_per_tonne|BoosterCompEnergy
|BoosterCompCapex_per_tonne_p_hr_yr|BoosterCompCapex_p_MWh_yr
|H2PipeCap_tonne_per_mile|H2PipeCap_MW_per_mile
|Max_Flow_Tonne_p_Hr_Per_Pipe|Max_Flow_MW_p_Hr_Per_Pipe

#### Table 10:  ThreeZones/HSC_trucks.csv
| Previous Column Name | Current Column Name
| ------ | -------
|H2TruckType
|LDS
|New_Build
|Existing_Number
|Existing_Energy_Cap_tonne|Existing_Energy_Cap_MWh
|Inv_Cost_p_unit_p_yr
|Existing_Energy_Cap_tonne_z1|Existing_Energy_Cap_MW_z1
|Existing_Energy_Cap_tonne_z2|Existing_Energy_Cap_MW_z2
|Existing_Energy_Cap_tonne_z3|Existing_Energy_Cap_MW_z3
|TruckCap_tonne_per_unit|TruckCap_MW_per_unit
|Inv_Cost_Energy_p_tonne_yr|Inv_Cost_Energy_p_MWh_yr
|Fixed_OM_Cost_Energy_p_tonne_yr|Fixed_OM_Cost_Energy_p_MWh_yr
|H2TruckCompressionEnergy
|H2TruckCompressionUnitOpex
|Max_Energy_Cap_tonne|Max_Energy_Cap_MWh
|Min_Energy_Cap_tonne|Min_Energy_Cap_MWh
|Full_weight_tonne_per_unit
|Empty_weight_tonne_per_unit
|AvgTruckSpeed_mile_per_hour
|H2TruckUnitOpex_per_mile_full
|H2TruckUnitOpex_per_mile_empty
|H2TLoss_per_mile
|H2TLoss_per_mile_1
|lifetime
|Fuel
|Fuel_MMBTU_per_mile
|Power_MW_per_mile
|H2_tonne_per_mile|H2_MW_per_mile


#### Table 11: ThreeZones_Liquid/HSC_G2P.csv
| Previous Column Names | Current Column Name
| ------ | ---------|
|H2_Resource
|Zone
|Commit
|New_Build
|etaG2P_MWh_p_tonne|etaG2P
|Inv_Cost_p_MW_p_yr
|Fixed_OM_p_MW_yr
|Var_OM_Cost_p_MWh
|Max_Cap_MW
|Min_Cap_MW
|Existing_Cap_MW
|Cap_Size_MW
|Ramp_Up_Percentage
|Ramp_Down_Percentage
|G2P_min_output
|Start_Cost_per_MW
|Up_Time
|Down_Time

#### Table 12: ThreeZones_Liquid/HSC_generation.csv
| Previous Column Names | Current Column Name
| ------ | ---------|
|H2_Resource
|Zone
|H2_FLEX
|H2_LIQ
|H2_GEN_TYPE
|H2_STOR
|LDS
|Blue_H2
|Grey_H2
|New_Build
|etaP2G_MWh_p_tonne|etaP2G
|etaFuel_MMBtu_p_tonne|etaFuel_MMBtu_p_MWh
|Inv_Cost_p_tonne_p_hr_yr|Inv_Cost_p_MWh_yr
|Inv_Cost_Charge_p_tonne_p_hr_yr|Inv_Cost_Charge_p_MWh_yr
|Inv_Cost_Energy_p_tonne_yr|Inv_Cost_Energy_p_MWh_yr
|Fixed_OM_Cost_p_tonne_p_hr_yr|Fixed_OM_Cost_p_MWh_yr
|Fixed_OM_Cost_Charge_p_tonne_p_hr_yr|Fixed_OM_Cost_Charge_p_MWh_yr
|Fixed_OM_Cost_Energy_p_tonne_yr|Fixed_OM_Cost_Energy_p_MWh_yr
|Var_OM_Cost_p_tonne|Var_OM_Cost_p_MWh
|Var_OM_Cost_Charge_p_tonne|Var_OM_Cost_Charge_p_MWh
|Fuel
|Max_Cap_tonne_p_hr|Max_Cap_MWh
|Min_Cap_tonne_p_hr|Min_Cap_MWh
|Max_Charge_Cap_tonne_p_hr|Max_Charge_Cap_MWh
|Min_Charge_Cap_tonne_p_hr|Min_Charge_Cap_MWh
|Max_Energy_Cap_tonne|Max_Energy_Cap_MWh
|Min_Energy_Cap_tonne|Min_Energy_Cap_MWh
|Existing_Cap_tonne_p_hr|Existing_Cap_MWh
|Existing_Charge_Cap_tonne_p_hr|Existing_Charge_Cap_MWh
|Existing_Energy_Cap_tonne|Existing_Energy_Cap_MWh
|Cap_Size_tonne_p_hr|Cap_Size_MWh
|Ramp_Up_Percentage
|Ramp_Down_Percentage
|H2Gen_min_output
|H2Stor_min_level
|H2Stor_max_level
|H2Stor_self_discharge_rate_p_hour
|H2Stor_Charge_MWh_p_tonne|H2Stor_Charge
|H2Stor_Charge_MMBtu_p_tonne|H2Stor_Charge_MMBtu_p_MWh
|H2Stor_eff_charge
|H2Stor_eff_discharge
|Start_Cost_per_tonne_p_hr|Start_Cost_per_MW_p_hr
|Up_Time
|Down_Time
|Flexible_Demand_Energy_Eff
|Max_Flexible_Demand_Delay
|Max_Flexible_Demand_Advance
|CCS_Rate

#### Table 13: ThreeZones_Liquid/HSC_load_data_liquid.csv
| Previous Column Names | Current Column Name
| ------ | ---------|
|Voll
|Demand_Segment
|Cost_of_Demand_Curtailment_per_Tonne|Cost_of_Demand_Curtailment_p_MWh
|Max_Demand_Curtailment
|Rep_Periods
|Timesteps_per_Rep_Period
|Sub_Weights
|Time_Index
|Load_liqH2_tonne_per_hr_z1|Load_liqH2_MW_z1
|Load_liqH2_tonne_per_hr_z2|Load_liqH2_MW_z2
|Load_liqH2_tonne_per_hr_z3|Load_liqH2_MW_z3

#### Table 14: ThreeZones_Liquid/HSC_load_data.csv
| Previous Column Names | Current Column Name
| ------ | ---------|
|Voll
|Demand_Segment
|Cost_of_Demand_Curtailment_per_Tonne
|Max_Demand_Curtailment
|Rep_Periods
|Timesteps_per_Rep_Period
|Sub_Weights
|Time_Index
|Load_H2_tonne_per_hr_z1
|Load_H2_tonne_per_hr_z2
|Load_H2_tonne_per_hr_z3
Columns from tonne to MW:
|Cost_of_Demand_Curtailment_per_Tonne|Cost_of_Demand_Curtailment_p_MWh
|Load_H2_tonne_per_hr_z1|Load_H2_MW_z1
|Load_H2_tonne_per_hr_z2|Load_H2_MW_z2
|Load_H2_tonne_per_hr_z3|Load_H2_MW_z3

#### Table 15: ThreeZones_Liquid/HSC_pipelines.csv
| Previous Column Names | Current Column Name
| ------ | ---------|
|H2_Pipelines
|z1
|z2
|z3
|Max_No_Pipe
|Existing_No_Pipe
|Max_Flow_Tonne_p_Hr_Per_Pipe|Max_Flow_MW_p_Hr_Per_Pipe
|H2Pipe_Inv_Cost_per_mile_yr
|Pipe_length_miles
|H2PipeCap_tonne_per_mile|H2PipeCap_MW_per_mile
|Min_pipecap_stor_frac
|len_bw_comp_mile
|BoosterCompCapex_per_tonne_p_hr_yr|BoosterCompCapex_p_MWh_yr
|BoosterCompEnergy_MWh_per_tonne|BoosterCompEnergy
|H2PipeCompCapex
|H2PipeCompEnergy

#### Table 16: ThreeZones_Liquid/HSC_trucks.csv
| Previous Column Names | Current Column Name
| ------ | ---------|
|H2TruckType
|LDS
|New_Build
|Existing_Number
|Inv_Cost_p_unit_p_yr
|Existing_Energy_Cap_tonne_z1|Existing_Energy_Cap_MW_z1
|Existing_Energy_Cap_tonne_z2|Existing_Energy_Cap_MW_z2
|Existing_Energy_Cap_tonne_z3|Existing_Energy_Cap_MW_z3
|TruckCap_tonne_per_unit|TruckCap_MW_per_unit
|Inv_Cost_Energy_p_tonne_yr|Inv_Cost_Energy_p_MWh_yr
|Fixed_OM_Cost_Energy_p_tonne_yr|Fixed_OM_Cost_Energy_p_MWh_yr
|H2TruckCompressionEnergy
|H2TruckCompressionUnitOpex
|Max_Energy_Cap_tonne|Max_Energy_Cap_MWh
|Min_Energy_Cap_tonne|Min_Energy_Cap_MWh
|Full_weight_tonne_per_unit
|Empty_weight_tonne_per_unit
|AvgTruckSpeed_mile_per_hour
|H2TruckUnitOpex_per_mile_full
|H2TruckUnitOpex_per_mile_empty
|H2_tonne_per_mile|H2_MW_per_mile
|lifetime
|Fuel
|Fuel_MMBTU_per_mile
|Power_MW_per_mile
|H2_tonne_per_mile


#### Table 17: NorthSea_2030/HSC_G2P.csv
| Previous Column Names | Current Column Name
| ------ | ---------|
|H2_Resource
|Zone
|Commit
|New_Build
|etaG2P_MWh_p_tonne|etaG2P
|Inv_Cost_p_MW_p_yr
|Fixed_OM_p_MW_yr
|Var_OM_Cost_p_MWh
|Max_Cap_MW
|Min_Cap_MW
|Existing_Cap_MW
|Cap_Size_MW
|Ramp_Up_Percentage
|Ramp_Down_Percentage
|G2P_min_output
|Start_Cost_per_MW
|Up_Time
|Down_Time


#### Table 18: NorthSea_2030/HSC_generation.csv
| Previous Column Names | Current Column Name
| ------ | ---------|
|H2_Resource
|Zone
|H2_FLEX
|H2_GEN_TYPE
|H2_STOR
|LDS
|Blue_H2
|Grey_H2
|New_Build
|etaP2G_MWh_p_tonne|etaP2G
|etaFuel_MMBtu_p_tonne|etaFuel_MMBtu_p_MWh
|Inv_Cost_p_tonne_p_hr_yr|Inv_Cost_p_MWh_yr
|Inv_Cost_Charge_p_tonne_p_hr_yr|Inv_Cost_Charge_p_MWh_yr
|Inv_Cost_Energy_p_tonne_yr|Inv_Cost_Energy_p_MWh_yr
|Fixed_OM_Cost_p_tonne_p_hr_yr|Fixed_OM_Cost_p_MWh_yr
|Fixed_OM_Cost_Charge_p_tonne_p_hr_yr|Fixed_OM_Cost_Charge_p_MWh_yr
|Fixed_OM_Cost_Energy_p_tonne_yr|Fixed_OM_Cost_Energy_p_MWh_yr
|Var_OM_Cost_p_tonne|Var_OM_Cost_p_MWh
|Var_OM_Cost_Charge_p_tonne|Var_OM_Cost_Charge_p_MWh
|Fuel
|Max_Cap_tonne_p_hr|Max_Cap_MWh
|Min_Cap_tonne_p_hr|Min_Cap_MWh
|Max_Charge_Cap_tonne_p_hr|Max_Charge_Cap_MWh
|Min_Charge_Cap_tonne_p_hr|Min_Charge_Cap_MWh
|Max_Energy_Cap_tonne|Max_Energy_Cap_MWh
|Min_Energy_Cap_tonne|Min_Energy_Cap_MWh
|Existing_Cap_tonne_p_hr|Existing_Cap_MWh
|Existing_Charge_Cap_tonne_p_hr|Existing_Charge_Cap_MWh
|Existing_Energy_Cap_tonne|Existing_Energy_Cap_MWh
|Cap_Size_tonne_p_hr|Cap_Size_MWh
|Ramp_Up_Percentage
|Ramp_Down_Percentage
|H2Gen_min_output
|H2Stor_min_level
|H2Stor_max_level
|H2Stor_self_discharge_rate_p_hour
|H2Stor_Charge_MWh_p_tonne|H2Stor_Charge
|H2Stor_Charge_MMBtu_p_tonne|H2Stor_Charge_MMBtu_p_MWh
|H2Stor_eff_charge
|H2Stor_eff_discharge
|Start_Cost_per_tonne_p_hr|Start_Cost_per_MW_p_hr
|Up_Time
|Down_Time
|Flexible_Demand_Energy_Eff
|Max_Flexible_Demand_Delay
|Max_Flexible_Demand_Advance
|CCS_Rate


#### Table 19: NorthSea_2030/HSC_load_datacsv
| Previous Column Names | Current Column Name
| ------ | ---------|
|Voll
|Demand_Segment
|Cost_of_Demand_Curtailment_per_Tonne|Cost_of_Demand_Curtailment_p_MWh
|Max_Demand_Curtailment
|Rep_Periods
|Timesteps_per_Rep_Period
|Sub_Weights
|Time_Index
|Load_H2_tonne_per_hr_z1|Load_H2_MW_z1
|Load_H2_tonne_per_hr_z2|Load_H2_MW_z2
|Load_H2_tonne_per_hr_z3|Load_H2_MW_z3
|Load_H2_tonne_per_hr_z4|Load_H2_MW_z4
|Load_H2_tonne_per_hr_z5|Load_H2_MW_z5
|Load_H2_tonne_per_hr_z6|Load_H2_MW_z6
|Load_H2_tonne_per_hr_z7|Load_H2_MW_z7
|Load_H2_tonne_per_hr_z8|Load_H2_MW_z8
|Load_H2_tonne_per_hr_z9|Load_H2_MW_z9
|Load_H2_tonne_per_hr_z10|Load_H2_MW_z10

#### Table 20: NorthSea_2030/HSC_pipelines.csv
| Previous Column Names | Current Column Name
| ------ | ---------|
|H2_Pipelines
|z1
|z2
|z3
|z4
|z5
|z6
|z7
|z8
|z9
|z10
|Max_No_Pipe
|Existing_No_Pipe
|Max_Flow_Tonne_p_Hr_Per_Pipe|Max_Flow_MW_p_Hr_Per_Pipe
|H2Pipe_Inv_Cost_per_mile_yr
|Pipe_length_miles
|H2PipeCap_tonne_per_mile|H2PipeCap_MW_per_mile
|H2PipeCompCapex
|H2PipeCompEnergy
|Min_pipecap_stor_frac
|len_bw_comp_mile
|BoosterCompCapex_per_tonne_p_hr_yr|BoosterCompCapex_p_MWh_yr
|BoosterCompEnergy_MWh_per_tonne|BoosterCompEnergy

#### Table 21: Eastern_US_CSC/ThreeZones/HSC_G2P.csv
| Previous Column Names | Current Column Name
| ------ | ---------|
|H2_Resource
|Zone
|Commit
|New_Build
|etaG2P_MWh_p_tonne|etaG2P
|Inv_Cost_p_MW_p_yr
|Fixed_OM_p_MW_yr
|Var_OM_Cost_p_MWh
|Max_Cap_MW
|Min_Cap_MW
|Existing_Cap_MW
|Cap_Size_MW
|Ramp_Up_Percentage
|Ramp_Down_Percentage
|G2P_min_output
|Start_Cost_per_MW
|Up_Time
|Down_Time
|CapRes_1
|CapRes_2
|CapRes_3
|CapRes_4
|CapRes_5
|CapRes_6
|CapRes_7
|CapRes_8
|CapRes_9
Columns from tonne to MW:

#### Table 22: Eastern_US_CSC/ThreeZones/HSC_generation.csv
| Previous Column Names | Current Column Name
| ------ | ---------|
|H2_Resource
|Zone
|H2_FLEX
|H2_GEN_TYPE
|H2_Electrolyzer
|Blue_H2
|Grey_H2
|H2_STOR
|LDS
|New_Build
|etaP2G_MWh_p_tonne
|etaFuel_MMBtu_p_tonne
|Inv_Cost_p_tonne_p_hr_yr
|Inv_Cost_Charge_p_tonne_p_hr_yr
|Inv_Cost_Energy_p_tonne_yr
|Fixed_OM_Cost_p_tonne_p_hr_yr
|Fixed_OM_Cost_Charge_p_tonne_p_hr_yr
|Fixed_OM_Cost_Energy_p_tonne_yr
|Var_OM_Cost_p_tonne
|Var_OM_Cost_Charge_p_tonne
|Fuel
|Max_Cap_tonne_p_hr
|Min_Cap_tonne_p_hr
|Max_Charge_Cap_tonne_p_hr
|Min_Charge_Cap_tonne_p_hr
|Max_Energy_Cap_tonne
|Min_Energy_Cap_tonne
|Existing_Cap_tonne_p_hr
|Existing_Charge_Cap_tonne_p_hr
|Existing_Energy_Cap_tonne
|Cap_Size_tonne_p_hr
|Ramp_Up_Percentage
|Ramp_Down_Percentage
|H2Gen_min_output
|H2Stor_min_level
|H2Stor_max_level
|H2Stor_self_discharge_rate_p_hour
|H2Stor_Charge_MWh_p_tonne
|H2Stor_Charge_MMBtu_p_tonne
|H2Stor_eff_charge
|H2Stor_eff_discharge
|Start_Cost_per_tonne_p_hr
|Up_Time
|Down_Time
|Flexible_Demand_Energy_Eff
|Max_Flexible_Demand_Delay
|Max_Flexible_Demand_Advance
|CCS_Rate
|CapRes_1
|CapRes_2
|CapRes_3
Columns from tonne to MW:
|etaP2G_MWh_p_tonne|etaP2G
|etaFuel_MMBtu_p_tonne|etaFuel_MMBtu_p_MWh
|Var_OM_Cost_p_tonne|Var_OM_Cost_p_MWh
|Var_OM_Cost_Charge_p_tonne|Var_OM_Cost_Charge_p_MWh
|Max_Energy_Cap_tonne|Max_Energy_Cap_MWh
|Min_Energy_Cap_tonne|Min_Energy_Cap_MWh
|Existing_Energy_Cap_tonne|Existing_Energy_Cap_MWh
|H2Stor_Charge_MWh_p_tonne|H2Stor_Charge
|H2Stor_Charge_MMBtu_p_tonne|H2Stor_Charge_MMBtu_p_MWh
|Max_Cap_tonne_p_hr|Max_Cap_MWh
|Min_Cap_tonne_p_hr|Min_Cap_MWh
|Max_Charge_Cap_tonne_p_hr|Max_Charge_Cap_MWh
|Min_Charge_Cap_tonne_p_hr|Min_Charge_Cap_MWh
|Existing_Cap_tonne_p_hr|Existing_Cap_MWh
|Existing_Charge_Cap_tonne_p_hr|Existing_Charge_Cap_MWh
|Cap_Size_tonne_p_hr|Cap_Size_MWh
|Start_Cost_per_tonne_p_hr|Start_Cost_per_MW_p_hr
|Inv_Cost_p_tonne_p_hr_yr|Inv_Cost_p_MWh_yr
|Inv_Cost_Charge_p_tonne_p_hr_yr|Inv_Cost_Charge_p_MWh_yr
|Fixed_OM_Cost_p_tonne_p_hr_yr|Fixed_OM_Cost_p_MWh_yr
|Fixed_OM_Cost_Charge_p_tonne_p_hr_yr|Fixed_OM_Cost_Charge_p_MWh_yr
|Inv_Cost_Energy_p_tonne_yr|Inv_Cost_Energy_p_MWh_yr
|Fixed_OM_Cost_Energy_p_tonne_yr|Fixed_OM_Cost_Energy_p_MWh_yr


#### Table 23: Eastern_US_CSC/ThreeZones/HSC_load_data.csv
| Previous Column Names | Current Column Name
| ------ | ---------|
|Voll
|Demand_Segment
|Cost_of_Demand_Curtailment_per_Tonne|Cost_of_Demand_Curtailment_p_MWh
|Max_Demand_Curtailment
|Rep_Periods
|Timesteps_per_Rep_Period
|Sub_Weights
|Time_Index
|Load_H2_tonne_per_hr_z1|Load_H2_MW_z1
|Load_H2_tonne_per_hr_z2|Load_H2_MW_z2
|Load_H2_tonne_per_hr_z3|Load_H2_MW_z3

#### Table 24: Eastern_US_CSC/ThreeZones/HSC_pipelines.csv
| Previous Column Names | Current Column Name
| ------ | ---------|
|H2_Pipelines
|z1
|z2
|z3
|Max_No_Pipe
|Existing_No_Pipe
|Max_Flow_Tonne_p_Hr_Per_Pipe|Max_Flow_MW_p_Hr_Per_Pipe
|H2Pipe_Inv_Cost_per_mile_yr
|Pipe_length_miles
|H2PipeCap_tonne_per_mile|H2PipeCap_MW_per_mile
|Min_pipecap_stor_frac
|len_bw_comp_mile
|BoosterCompEnergy_MWh_per_tonne|BoosterCompEnergy
|BoosterCompCapex_per_tonne_p_hr_yr|BoosterCompCapex_p_MWh_yr
|H2PipeCompCapex
|H2PipeCompEnergy


#### Table 25: Eastern_US_CSC/ThreeZones/HSC_trucks.csv
| Previous Column Names | Current Column Name
| ------ | ---------|
|H2TruckType
|LDS
|New_Build
|Existing_Number
|Existing_Energy_Cap_tonne|Existing_Energy_Cap_MWh
|Inv_Cost_p_unit_p_yr
|Existing_Energy_Cap_tonne_z1|Existing_Energy_Cap_MW_z1
|Existing_Energy_Cap_tonne_z2|Existing_Energy_Cap_MW_z2
|Existing_Energy_Cap_tonne_z3|Existing_Energy_Cap_MW_z3
|Existing_Energy_Cap_tonne_z4|Existing_Energy_Cap_MW_z4
|Existing_Energy_Cap_tonne_z5|Existing_Energy_Cap_MW_z5
|Existing_Energy_Cap_tonne_z6|Existing_Energy_Cap_MW_z6
|Existing_Energy_Cap_tonne_z7|Existing_Energy_Cap_MW_z7
|Existing_Energy_Cap_tonne_z8|Existing_Energy_Cap_MW_z8
|Existing_Energy_Cap_tonne_z9|Existing_Energy_Cap_MW_z9
|TruckCap_tonne_per_unit|TruckCap_MW_per_unit
|Inv_Cost_Energy_p_tonne_yr|Inv_Cost_Energy_p_MWh_yr
|Fixed_OM_Cost_Energy_p_tonne_yr|Fixed_OM_Cost_Energy_p_MWh_yr
|H2TruckCompressionEnergy
|H2TruckCompressionUnitOpex
|Max_Energy_Cap_tonne|Max_Energy_Cap_MWh
|Min_Energy_Cap_tonne|Min_Energy_Cap_MWh
|Full_weight_tonne_per_unit
|Empty_weight_tonne_per_unit
|AvgTruckSpeed_mile_per_hour
|H2TruckUnitOpex_per_mile_full
|H2TruckUnitOpex_per_mile_empty
|H2TLoss_per_mile
|H2TLoss_per_mile_1
|lifetime
|Fuel
|Fuel_MMBTU_per_mile
|Power_MW_per_mile
|H2_tonne_per_mile|H2_MW_per_mile



