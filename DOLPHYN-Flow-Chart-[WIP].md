## DOLPHYN Flow Chart

```mermaid
flowchart TD
    subgraph load_inputs
        load_load_data --> load_fuels_data --> load_generators_data --> load_generators_variability
        load_generators_variability --> load_csr_check{CSR on?}

        load_csr_check --> |Yes| load_cap_reserve_margin --> load_res_check
        load_csr_check --> |No| load_cap_reserve_margin_trans --> load_res_check

        load_res_check{Reserves?} --> |Yes| load_reserves_data --> load_mincap_check
        load_res_check --> |No| load_mincap_check

        load_mincap_check{Min. Cap req?} --> |Yes| load_minimum_capacity_requirement --> load_esr_check
        load_mincap_check --> |No| load_esr_check

        load_esr_check{ESR on?} --> |Yes| load_energy_share_requirement --> load_co2_check
        load_esr_check --> |No| load_co2_check

        load_co2_check{CO2 cap > 0?} --> |Yes| load_co2_cap --> load_period_check
        load_co2_check --> |No| load_period_check

        load_period_check{Period mapping?} --> |Yes| load_period_map --> return
        load_period_check --> |No| return[Return inputs]
    end
    subgraph input_files
        subgraph settings
            direction LR
            setup_genx[/genx_settings/]
            setup_global[/global_settings/]
            setup_solver[/solver_settings/]
        end
        subgraph genx
            direction LR
            genx_gendata[/Generators_data.csv/]
            genx_genvar[/Generators_variability.csv/]
            genx_fuels[/Fuels_data.csv/]
            genx_load[/Load_data.csv/]
            genx_net[/Network.csv/]
            genx_co2[/CO2_cap.csv/]
            genx_csr[/Capacity_reserve_margin.csv/]
            genx_esr[/Energy_share_requirement.csv/]
            genx_mcr[/Minimum_capacity_requirement.csv/]
            genx_res[/Reserves.csv/]
        end
        subgraph HSC
            direction LR
            hsc_gen[/HSC_generation.csv/]
            hsc_genvar[/HSC_generators_variability.csv/]
            hsc_g2p[/HSC_G2P.csv/]
            hsc_load[/HSC_load_data.csv/]
            hsc_g2pvar[/HSC_g2p_variability.csv/]
            hsc_co2[/HSC_CO2_cap.csv/]
            hsc_pipe[/HSC_pipelines.csv/]
            hsc_truck[/HSC_trucks.csv/]
            hsc_dist[/HSC_zone_distances_miles.csv/]
        end
    end
    settings -.-> get_settings[Get settings] -.-> setup[(Setup)]
    genx -.-> load_inputs
    get_settings --> load_inputs
    setup -.-> load_inputs
    load_inputs -.-> inputs[(Inputs)]

    %%inputs_load --> load_load_data
    %%load_load_data --> inputs_load;
    %%load_load_data -->|T| inputs_load
    %%load_load_data -->|SEG| inputs_load
    %%load_load_data -->|omega| inputs_load
    %%load_load_data -->|REP_PERIOD| inputs_load
    %%load_load_data -->|H| inputs_load
    %%load_load_data -->|Weights| inputs_load
    %%load_load_data -->|hours_per_subperiod| inputs_load
    %%load_load_data -->|INTERIOR_SUBPERIODS| inputs_load
    %%load_load_data -->|Voll| inputs_load
    %%load_load_data -->|pD| inputs_load
    %%load_load_data -->|pC_D_Curtail| inputs_load
    %%load_load_data -->|pMax_D_Curtail| inputs_load
```