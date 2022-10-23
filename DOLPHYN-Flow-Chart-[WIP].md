## DOLPHYN Flow Chart

```mermaid
flowchart TD
  subgraph input_files
    subgraph genx
    data_g1[(Generators_data.csv)]
    data_g2[(Generators_variability.csv)]
    data_g3[(Fuels_data.csv)]
    data_g4[(Load_data.csv)]
    data_g5[(Network.csv)]
    data_g6[(CO2_cap.csv)]
    data_g7[(Capacity_reserve_margin.csv)]
    data_g8[(Energy_share_requirement.csv)]
    data_g9[(Minimum_capacity_requirement.csv)]
    data_g10[(Reserver.csv)]
    end
    subgraph HSC
    data_h1[(HSC_generation.csv)]
    data_h2[(HSC_generators_variability.csv)]
    data_h3[(HSC_G2P.csv)]
    data_h4[(HSC_load_data.csv)]
    data_h5[(HSC_h2p_variability.csv)]
    data_h6[(HSC_CO2_cap.csv)]
    data_h7[(HSC_pipelines.csv)]
    data_h8[(HSC_trucks.csv)]
    data_h9[(HSC_zone_distances_miles.csv)]
    end
  end
```