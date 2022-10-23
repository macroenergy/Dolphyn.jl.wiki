## DOLPHYN Flow Chart

```mermaid
flowchart TD
  subgraph input_files
    subgraph genx
    data1[(Generators_data.csv)]
    data2[(Generators_variability.csv)]
    data3[(Fuels_data.csv)]
    data4[(Load_data.csv)]
    data5[(Network.csv)]
    data6[(CO2_cap.csv)]
    end
  end
```