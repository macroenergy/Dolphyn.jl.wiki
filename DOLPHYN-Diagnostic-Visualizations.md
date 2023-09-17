[NOTE: These changes are not currently added to the main branch]

As part of the standard run procedure, DOLPHYN can create standardized visualization to help user diagnose model results and performance. Under the '''src''' directory, the '''viz_tools''' directory exists, which contains functions needed to create visual DOLPHYN outputs. The current framework utilizes python data wrangling and visualization packages. Note these visualizations are meant to be a starting point for analysis and are merely diagnostic.

To add further visualizations:
1. Add required data wrangling functions to '''viz_tools/src/data_wrangling'''
2. Add required visualizations functions to '''viz_tools/src/viz'''
3. Modify '''viz_tools/src/data_viz_main.py''' to leverage newly created functions. Make sure you import these newly created functions at the top of the file. 

If you are planning of utilizing python packages that are not currently being used, modify the DOLPHYN.jl file to add the necessary packages using the '''Conda.add()''' command.  



