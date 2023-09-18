[NOTE: These changes are not currently added to the main branch]

As part of the standard run procedure, DOLPHYN can create standardized visualization to help user diagnose model results and performance. Under the `src` directory, the `viz_tools` directory exists, which contains functions needed to create visual DOLPHYN outputs. The current framework utilizes python data wrangling and visualization packages. Note these visualizations are meant to be a starting point for analysis and are merely diagnostic.

To add further visualizations:
1. Data Wrangling: Develop function that wrangles data in the desired format for plotting. Add this data wrangling functions to `viz_tools/src/data_wrangling.py.
* Data wrangling generally involves "binning" tech types together and renaming them for plotting. This will likely require significant user interaction to get the binning in the desired format since each GenX/DOLPHYN user will likely have their own nomenclature or specific technology types that they are modeling.
* In the data_wrangling.py there are two dictionaries, "elec_bins" & "h2_bins" that searches for key words to bin technology types together. For example, for elec_bins one of the entries is 'hydroelectric': ['hydro', 'hydroelectric', 'ror']. This means that the script will look for technology names that have 'hydro', 'hydroelectric', 'ror' and assign all of them to the "hydroelectric" bin.
* The user may modify these dictionaries as they see fit for their own modeling purposes.
* If a technology type is not successfully binned by the dictionaries, it will still be plotted as its own unique technology type.
2. Data Visualization: Develop data visualization function that takes the wrangled data formatted in step 1. and creates the desired visualization. Add the visualizations functions to `viz_tools/src/create_viz.py`
* The create_viz.py script has default colors for the binned resources in data_wrangling.py. These colors are defined at the top of the create_viz.py script and are called "elec_colors" and "h2_colors".
* The user is welcome to change these colors as they see fit.
* If a particular technology is not identified, the script will automatically assign a "backup color" to that unidentified technology. The script will also print a warning stating that a technology was not identified.
3. Modify `viz_tools/src/data_viz_main.py` to leverage newly created functions. This is where you will import these newly created functions in `viz_tools/src/data_wrangling.py` and `viz_tools/src/viz` at the top of the file.
4. Add wiki page describing what the data visualization function is for and how to use it.

If you are planning of utilizing python packages that are not currently being used, modify the DOLPHYN.jl file to add the necessary packages using the `Conda.add()` command.  





