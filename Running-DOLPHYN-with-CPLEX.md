NOTE: these instructions presume that you have installed CPLEX on your machine

**Changes to Dolphyn.jl**
Comment out “using Gurobi”
ADD “using CPLEX”

**Project.toml** 
*ADD* CPLEX = "a076750e-1247-5638-91d2-ce28b192dca0"


**global_model_settings.yml**
Change Solver to CPLEX

**genx_settings.yml**
Change Solver to CPLEX

 **Set path to folder where you’ve downloaded CPLEX**
export CPLEX_STUDIO_DIR2211=/Applications/CPLEX_Studio_Community2211

export CPLEX_STUDIO_KEY_SERVER=https://scx-cos.docloud.ibm.com/cos/query/v1/apikeys

**Replace with your license key**
export CPLEX_STUDIO_KEY=api_cos_...

**Set path to Julia bin**
export PATH="/Applications/Julia-1.8.app/Contents/Resources/julia/bin:$PATH"

**Change the directory to the folder of your example case**
Cd *insert pathname to the folder where run.jl exists for the case you are running*

**Paste the following together**
Julia --project=*insert pathname for DOLPHYN folder* *insert run.jl pathname for the case you are running*

**Tip**: once you are in a folder in Finder, you can copy the pathname by holding option and right-clicking the icon that appears towards the bottom of your Finder and selecting “Copy ‘folder/file’ as Pathname”

_Credit: Mark Lozano -RMI_