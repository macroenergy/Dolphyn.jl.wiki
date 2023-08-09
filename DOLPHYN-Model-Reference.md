# Model Variables and Expressions
## Variables
|Variable name|created|accessed|
|:-|:-|:-|
|vH2CAPCHARGE|h2_storage_investment.jl|h2_storage_investment_charge.jl, write_h2_capacity.jl, h2_storage_investment.jl|
|vH2CAPENERGY|h2_storage_investment.jl|write_h2_capacity.jl, h2_storage_investment_energy.jl, h2_storage_investment.jl|
|vH2G2P|h2_g2p_all.jl|h2_g2p.jl, write_g2p_capacity.jl, write_h2_g2p.jl, h2_g2p_all.jl, write_h2_balance.jl, h2_g2p_no_commit.jl, h2_g2p_investment.jl, h2_g2p_commit.jl|
|vH2G2PCOMMIT|h2_g2p_commit.jl|h2_g2p_commit.jl|
|vH2G2PNewCap|h2_g2p_investment.jl|write_g2p_capacity.jl, h2_g2p_investment.jl, h2_g2p_commit.jl|
|vH2G2PRetCap|h2_g2p_investment.jl|write_g2p_capacity.jl, h2_g2p_all.jl, h2_g2p_investment.jl, h2_g2p_commit.jl|
|vH2G2PShut|h2_g2p_commit.jl|h2_g2p_commit.jl|
|vH2G2PStart|h2_g2p_commit.jl|h2_g2p_commit.jl|
|vH2Gen|h2_outputs.jl|h2_production_commit.jl, h2_production_all.jl, emissions_hsc.jl, h2_investment.jl, h2_long_duration_storage.jl, write_h2_capacity.jl, write_h2_balance.jl, h2_storage_all.jl, h2_production_no_commit.jl, h2_outputs.jl, write_h2_gen.jl, h2_production.jl, h2_flexible_demand.jl|
|vH2GenCOMMIT|h2_production_commit.jl|h2_production_commit.jl|
|vH2GenNewCap|h2_investment.jl|h2_production_commit.jl, h2_investment.jl, write_h2_capacity.jl|
|vH2GenRetCap|h2_investment.jl|h2_production_commit.jl, h2_production_all.jl, h2_investment.jl, write_h2_capacity.jl|
|vH2GenShut|h2_production_commit.jl|h2_production_commit.jl|
|vH2GenStart|h2_production_commit.jl|h2_production_commit.jl|
|vH2NPipe|h2_pipeline.jl|h2_pipeline.jl, write_h2_pipeline_expansion.jl|
|vH2NSE|h2_non_served.jl|co2_cap_hsc.jl, h2_non_served.jl, write_h2_balance.jl, co2_cap_power_hsc.jl, write_h2_nse.jl|
|vH2N_empty|h2_truck_all.jl|write_h2_truck_flow.jl, h2_truck_all.jl|
|vH2N_full|h2_truck_all.jl|write_h2_truck_flow.jl, h2_truck_all.jl|
|vH2Narrive_empty|h2_truck_all.jl|write_h2_truck_flow.jl, h2_truck_all.jl|
|vH2Narrive_full|h2_truck_all.jl|write_h2_truck_flow.jl, h2_truck_all.jl|
|vH2Navail_empty|h2_truck_all.jl|write_h2_truck_flow.jl, h2_truck_all.jl|
|vH2Navail_full|h2_truck_all.jl|write_h2_truck_flow.jl, h2_truck_all.jl|
|vH2Ncharged|h2_truck_all.jl|write_h2_truck_flow.jl, h2_truck_all.jl|
|vH2Ndepart_empty|h2_truck_all.jl|write_h2_truck_flow.jl, h2_truck_all.jl|
|vH2Ndepart_full|h2_truck_all.jl|write_h2_truck_flow.jl, h2_truck_all.jl|
|vH2Ndischarged|h2_truck_all.jl|write_h2_truck_flow.jl, h2_truck_all.jl|
|vH2Ntravel_empty|h2_truck_all.jl|write_h2_truck_flow.jl, h2_truck_all.jl|
|vH2Ntravel_full|h2_truck_all.jl|write_h2_truck_flow.jl, h2_truck_all.jl|
|vH2PipeFlow_neg|h2_pipeline.jl|h2_pipeline.jl|
|vH2PipeFlow_pos|h2_pipeline.jl|h2_pipeline.jl|
|vH2PipeLevel|h2_pipeline.jl|h2_pipeline.jl, write_h2_pipeline_flow.jl, write_h2_pipeline_level.jl|
|vH2RETCAPCHARGE|h2_storage_investment.jl|h2_storage_investment_charge.jl, write_h2_capacity.jl, h2_storage_investment.jl|
|vH2RETCAPENERGY|h2_storage_investment.jl|write_h2_capacity.jl, h2_storage_investment_energy.jl, h2_storage_investment.jl|
|vH2RetTruckEnergy|h2_truck_investment.jl|write_h2_truck_capacity.jl, h2_truck_investment.jl|
|vH2RetTruckNumber|h2_truck_investment.jl|write_h2_truck_capacity.jl, h2_truck_investment.jl|
|vH2S|h2_storage_all.jl|write_h2_storage.jl, h2_long_duration_storage.jl, h2_storage_all.jl|
|vH2SOCw|h2_long_duration_storage.jl|h2_long_duration_storage.jl|
|vH2TruckEnergy|h2_truck_investment.jl|write_h2_truck_capacity.jl, h2_truck_investment.jl|
|vH2TruckFlow|h2_truck_all.jl|write_h2_truck_flow.jl, h2_truck_all.jl|
|vH2TruckNumber|h2_truck_investment.jl|write_h2_truck_capacity.jl, h2_truck_investment.jl|
|vH2TruckSOCw|h2_long_duration_truck.jl|h2_long_duration_truck.jl|
|vH2TruckdSOC|h2_long_duration_truck.jl|h2_long_duration_truck.jl|
|vH2_CHARGE_FLEX|h2_flexible_demand.jl|write_h2_balance.jl, write_h2_charge.jl, h2_flexible_demand.jl|
|vH2_CHARGE_STOR|h2_storage_all.jl|emissions_hsc.jl, h2_long_duration_storage.jl, write_h2_balance.jl, h2_storage_all.jl, write_h2_charge.jl, h2_storage_asymmetric.jl|
|vP2G|h2_production_all.jl|h2_production_commit.jl, h2_production_all.jl, write_h2_elec_costs.jl, h2_production_no_commit.jl|
|vPG2P|h2_g2p_discharge.jl|write_p_g2p.jl, h2_g2p.jl, h2_g2p_no_commit.jl, h2_g2p_commit.jl, h2_g2p_discharge.jl|
|vS_H2_FLEX|h2_flexible_demand.jl|write_h2_storage.jl, h2_flexible_demand.jl|
|vZERO|generate_model.jl|h2_truck_investment.jl, generate_model.jl|
|vdH2SOC|h2_long_duration_storage.jl|h2_long_duration_storage.jl|
## Expressions
|Expression name|created|accessed|
|:-|:-|:-|
|OPEX_Truck|h2_truck_all.jl|write_h2_costs.jl, h2_truck_all.jl|
|OPEX_Truck_Compression|h2_truck_all.jl|write_h2_costs.jl, h2_truck_all.jl|
|Truck_carbon_emission|h2_truck_all.jl|h2_truck_all.jl|
|eAdditionalDemandByZone|generate_model.jl|generate_model.jl|
|eCFixH2Charge|h2_storage_investment.jl|write_h2_costs.jl, h2_storage_investment_charge.jl, h2_storage_investment.jl|
|eCFixH2Energy|h2_storage_investment.jl|write_h2_costs.jl, h2_storage_investment_energy.jl, h2_storage_investment.jl|
|eCFixH2TruckCharge|h2_truck_investment.jl|h2_truck_investment.jl|
|eCFixH2TruckEnergy|h2_truck_investment.jl|h2_truck_investment.jl|
|eCH2CompPipe|h2_pipeline.jl|h2_pipeline.jl|
|eCH2EmissionsPenaltybyPolicy|emissions_hsc.jl|emissions_hsc.jl|
|eCH2EmissionsPenaltybyZone|emissions_hsc.jl|emissions_hsc.jl, write_h2_costs.jl|
|eCH2G2PVar_out|h2_g2p_discharge.jl|write_h2_costs.jl, h2_g2p_discharge.jl|
|eCH2GenTotalEmissionsPenalty|emissions_hsc.jl|emissions_hsc.jl, write_h2_costs.jl|
|eCH2GenVar_out|h2_outputs.jl|write_h2_costs.jl, h2_outputs.jl|
|eCH2Pipe|h2_pipeline.jl|h2_pipeline.jl, write_h2_costs.jl|
|eCH2VarFlex_in|h2_flexible_demand.jl|write_h2_costs.jl, h2_flexible_demand.jl|
|eCVarH2Stor_in|h2_storage_all.jl|write_h2_costs.jl, h2_storage_all.jl|
|eDemandByZone|generate_model.jl|generate_model.jl|
|eGenerationByZone|generate_model.jl|h2_g2p.jl, co2_cap_power_hsc.jl, generate_model.jl|
|eGenerationByZoneG2P|h2_g2p.jl|h2_g2p.jl|
|eH2Balance|generate_model.jl|h2_production_commit.jl, h2_pipeline.jl, h2_truck_all.jl, h2_non_served.jl, h2_g2p_no_commit.jl, h2_g2p_commit.jl, h2_storage_all.jl, generate_model.jl, h2_production_no_commit.jl, h2_flexible_demand.jl|
|eH2BalanceDemandFlex|h2_flexible_demand.jl|h2_flexible_demand.jl|
|eH2BalanceNse|h2_non_served.jl|h2_non_served.jl|
|eH2BalanceStor|h2_storage_all.jl|h2_storage_all.jl|
|eH2CNSE|h2_non_served.jl|write_h2_costs.jl, h2_non_served.jl|
|eH2DemandByZoneG2P|generate_model.jl|co2_cap_hsc.jl, h2_g2p.jl, co2_cap_power_hsc.jl, generate_model.jl|
|eH2EmissionsByPlant|emissions_hsc.jl|emissions_hsc.jl|
|eH2EmissionsByZone|emissions_hsc.jl|write_h2_emissions.jl, emissions_hsc.jl, co2_cap_hsc.jl, co2_cap_power_hsc.jl|
|eH2EvapCommit|h2_production_commit.jl|h2_production_commit.jl|
|eH2EvapNoCommit|h2_production_no_commit.jl|h2_production_no_commit.jl|
|eH2G2PCFix|h2_g2p_investment.jl|write_h2_costs.jl, h2_g2p_investment.jl|
|eH2G2PCStart|h2_g2p_commit.jl|write_h2_costs.jl, h2_g2p_commit.jl|
|eH2G2PCommit|h2_g2p_commit.jl|h2_g2p_commit.jl|
|eH2G2PNoCommit|h2_g2p_no_commit.jl|h2_g2p_no_commit.jl|
|eH2G2PTotalCap|h2_g2p_investment.jl|write_g2p_capacity.jl, h2_g2p_all.jl, h2_g2p_no_commit.jl, h2_g2p_investment.jl, h2_g2p_commit.jl|
|eH2GenCFix|h2_investment.jl|write_h2_costs.jl, h2_investment.jl|
|eH2GenCStart|h2_production_commit.jl|h2_production_commit.jl, write_h2_costs.jl|
|eH2GenCommit|h2_production_commit.jl|h2_production_commit.jl|
|eH2GenNoCommit|h2_production_no_commit.jl|h2_production_no_commit.jl|
|eH2GenTotalCap|h2_investment.jl|h2_production_commit.jl, h2_production_all.jl, h2_investment.jl, h2_long_duration_storage.jl, write_h2_capacity.jl, h2_production_no_commit.jl, h2_flexible_demand.jl|
|eH2GenerationByZone|h2_production.jl|co2_cap_hsc.jl, co2_cap_power_hsc.jl, h2_production.jl|
|eH2LiqBalance|generate_model.jl|h2_production_commit.jl, h2_truck_all.jl, h2_storage_all.jl, generate_model.jl, h2_production_no_commit.jl|
|eH2LiqBalanceStor|h2_storage_all.jl|h2_storage_all.jl|
|eH2LiqCommit|h2_production_commit.jl|h2_production_commit.jl|
|eH2LiqNoCommit|h2_production_no_commit.jl|h2_production_no_commit.jl|
|eH2NPipeNew|h2_pipeline.jl|h2_pipeline.jl|
|eH2NetpowerConsumptionByAll|generate_model.jl|h2_production_commit.jl, h2_pipeline.jl, h2_truck_all.jl, h2_storage_all.jl, generate_model.jl, h2_production_no_commit.jl|
|eH2PipeFlow_net|h2_pipeline.jl|h2_pipeline.jl, write_h2_pipeline_flow.jl|
|eH2TotalCapEnergy|h2_storage_investment_energy.jl|h2_storage_all.jl, h2_storage_investment_energy.jl|
|eH2TruckFlow|h2_truck_all.jl|write_h2_transmission_flow.jl, h2_truck_all.jl, write_h2_balance.jl|
|eH2TruckLiqFlow|h2_truck_all.jl|h2_truck_all.jl|
|eH2TruckTravelConsumption|h2_truck_all.jl|h2_truck_all.jl|
|eHDemandByZone|generate_model.jl|h2_non_served.jl, generate_model.jl|
|eHGenerationByZone|generate_model.jl|generate_model.jl|
|eHTransmissionByZone|generate_model.jl|h2_pipeline.jl, generate_model.jl|
|eObj|generate_model.jl|h2_production_commit.jl, h2_pipeline.jl, emissions_hsc.jl, h2_investment.jl, h2_truck_all.jl, h2_storage_investment_charge.jl, h2_non_served.jl, h2_g2p_investment.jl, h2_truck_investment.jl, h2_g2p_commit.jl, h2_g2p_discharge.jl, h2_storage_all.jl, generate_model.jl, h2_outputs.jl, h2_storage_investment_energy.jl, h2_storage_investment.jl, h2_flexible_demand.jl|
|ePipeZoneDemand|h2_pipeline.jl|h2_pipeline.jl, write_h2_transmission_flow.jl, write_h2_balance.jl|
|ePowerBalance|generate_model.jl|h2_production_commit.jl, h2_pipeline.jl, h2_truck_all.jl, h2_g2p_no_commit.jl, h2_g2p_commit.jl, h2_storage_all.jl, generate_model.jl, h2_production_no_commit.jl|
|ePowerBalanceH2G2PCommit|h2_g2p_commit.jl|h2_g2p_commit.jl|
|ePowerBalanceH2G2PNoCommit|h2_g2p_no_commit.jl|h2_g2p_no_commit.jl|
|ePowerBalanceH2GenCommit|h2_production_commit.jl|h2_production_commit.jl|
|ePowerBalanceH2GenNoCommit|h2_production_no_commit.jl|h2_production_no_commit.jl|
|ePowerBalanceH2PipeCompression|h2_pipeline.jl|h2_pipeline.jl|
|ePowerBalanceH2Stor|h2_storage_all.jl|h2_storage_all.jl|
|ePowerbalanceH2TruckCompression|h2_truck_all.jl|h2_truck_all.jl|
|ePowerbalanceH2TruckTravel|h2_truck_all.jl|h2_truck_all.jl|
|eTotalCFixH2Charge|h2_storage_investment.jl|write_h2_costs.jl, h2_storage_investment_charge.jl, h2_storage_investment.jl|
|eTotalCFixH2Energy|h2_storage_investment.jl|write_h2_costs.jl, h2_storage_investment_energy.jl, h2_storage_investment.jl|
|eTotalCFixH2TruckCharge|h2_truck_investment.jl|write_h2_costs.jl, h2_truck_investment.jl|
|eTotalCFixH2TruckEnergy|h2_truck_investment.jl|write_h2_costs.jl, h2_truck_investment.jl|
|eTotalCH2G2PVarOut|h2_g2p_discharge.jl|write_h2_costs.jl, h2_g2p_discharge.jl|
|eTotalCH2G2PVarOutT|h2_g2p_discharge.jl|h2_g2p_discharge.jl|
|eTotalCH2GenVarOut|h2_outputs.jl|write_h2_costs.jl, h2_outputs.jl|
|eTotalCH2GenVarOutT|h2_outputs.jl|h2_outputs.jl|
|eTotalCH2VarFlexIn|h2_flexible_demand.jl|write_h2_costs.jl, h2_flexible_demand.jl|
|eTotalCH2VarFlexInT|h2_flexible_demand.jl|h2_flexible_demand.jl|
|eTotalCVarH2StorIn|h2_storage_all.jl|write_h2_costs.jl, h2_storage_all.jl|
|eTotalCVarH2StorInT|h2_storage_all.jl|h2_storage_all.jl|
|eTotalH2CNSE|h2_non_served.jl|write_h2_costs.jl, h2_non_served.jl|
|eTotalH2CNSET|h2_non_served.jl|h2_non_served.jl|
|eTotalH2CNSETS|h2_non_served.jl|h2_non_served.jl|
|eTotalH2CapCharge|h2_storage_investment.jl|h2_storage_investment_charge.jl, h2_storage_all.jl, h2_storage_asymmetric.jl, h2_storage_investment.jl|
|eTotalH2CapEnergy|h2_storage_investment.jl|h2_storage_investment.jl|
|eTotalH2G2PCFix|h2_g2p_investment.jl|write_h2_costs.jl, h2_g2p_investment.jl|
|eTotalH2G2PCStart|h2_g2p_commit.jl|write_h2_costs.jl, h2_g2p_commit.jl|
|eTotalH2G2PCStartT|h2_g2p_commit.jl|h2_g2p_commit.jl|
|eTotalH2GenCFix|h2_investment.jl|write_h2_costs.jl, h2_investment.jl|
|eTotalH2GenCStart|h2_production_commit.jl|h2_production_commit.jl, write_h2_costs.jl|
|eTotalH2GenCStartT|h2_production_commit.jl|h2_production_commit.jl|
|eTotalH2LiqCFix|h2_investment.jl|write_h2_costs.jl, h2_investment.jl|
|eTotalH2TruckEnergy|h2_truck_investment.jl|write_h2_truck_capacity.jl, h2_truck_all.jl, h2_truck_investment.jl|
|eTotalH2TruckNumber|h2_truck_investment.jl|write_h2_truck_capacity.jl, h2_truck_all.jl, h2_truck_investment.jl|
|eTransmissionByZone|generate_model.jl|generate_model.jl|

# Expression Mutations
## eObj
|Mutation|File|Explanation| 
|:-|:-|:-
|+= eCH2GenTotalEmissionsPenalty|emissions_hsc.jl| |
|+= eCH2GenTotalEmissionsPenalty|emissions_hsc.jl| |
|+= eTotalH2G2PCStart|h2_g2p_commit.jl| |
|+= eTotalCH2G2PVarOut|h2_g2p_discharge.jl| |
|+= eTotalH2G2PCFix|h2_g2p_investment.jl| |
|+= eTotalH2LiqCFix|h2_investment.jl| |
|+= eTotalH2GenCFix|h2_investment.jl| |
|+= eTotalH2CNSE|h2_non_served.jl| |
|+= eTotalCH2GenVarOut|h2_outputs.jl| |
|+= eCH2Pipe|h2_pipeline.jl| |
|+= eCH2CompPipe|h2_pipeline.jl| |
|+= eTotalH2GenCStart|h2_production_commit.jl| |
|+= eTotalCVarH2StorIn|h2_storage_all.jl| |
|+= eTotalCFixH2Charge|h2_storage_investment.jl| |
|+= eTotalCFixH2Energy|h2_storage_investment.jl| |
|+= eTotalCFixH2Charge|h2_storage_investment_charge.jl| |
|+= eTotalCFixH2Energy|h2_storage_investment_energy.jl| |
|+= OPEX_Truck|h2_truck_all.jl| |
|+= OPEX_Truck_Compression|h2_truck_all.jl| |
|+= eTotalCFixH2TruckCharge|h2_truck_investment.jl| |
|+= eTotalCFixH2TruckEnergy|h2_truck_investment.jl| |
## ePowerBalance
|Mutation|File|Explanation| 
|:-|:-|:-
|+= ePowerBalanceH2G2PCommit|h2_g2p_commit.jl| |
|+= ePowerBalanceH2G2PNoCommit|h2_g2p_no_commit.jl| |
|+= -ePowerBalanceH2PipeCompression|h2_pipeline.jl| |
|+= -ePowerBalanceH2GenCommit|h2_production_commit.jl| |
|+= -ePowerBalanceH2GenNoCommit|h2_production_no_commit.jl| |
|+= -ePowerBalanceH2Stor|h2_storage_all.jl| |
|+= -ePowerbalanceH2TruckCompression|h2_truck_all.jl| |
|+= -ePowerbalanceH2TruckTravel|h2_truck_all.jl| |
## eH2Balance
|Mutation|File|Explanation| 
|:-|:-|:-
|-= eH2G2PCommit|h2_g2p_commit.jl| |
|-= eH2G2PNoCommit|h2_g2p_no_commit.jl| |
|+= eH2BalanceNse|h2_non_served.jl| |
|+= ePipeZoneDemand|h2_pipeline.jl| |
|+= eH2GenCommit|h2_production_commit.jl| |
|-= eH2LiqCommit|h2_production_commit.jl| |
|+= eH2EvapCommit|h2_production_commit.jl| |
|+= eH2GenNoCommit|h2_production_no_commit.jl| |
|-= eH2LiqNoCommit|h2_production_no_commit.jl| |
|+= eH2EvapNoCommit|h2_production_no_commit.jl| |
|+= eH2BalanceStor|h2_storage_all.jl| |
|+= eH2TruckFlow|h2_truck_all.jl| |
|+= -eH2TruckTravelConsumption|h2_truck_all.jl| |

