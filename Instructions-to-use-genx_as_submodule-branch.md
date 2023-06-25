If you have DOLPHYN installed locally and are on the main branch, and are using Github Desktop to change branch to Genx_as_submodule, you will likely run into an error. For reference: Review PR 144 for all the changes in genx_as_submodule vs. main branch.

Here are the steps that worked for me.

- Do a fresh install of DOLPYHYN via the command line: 
git clone --recurse-submodules https://github.com/macroenergy/DOLPHYN

- Switch to genx_as_submodule
git checkout genx_as_submodule

- Initiate and update submodule via the following commands
git submodule init
git submodule update

- Open DOLPHYN folder in VS code and type following command in terminal
julia --project=.

- To RUN a model instance for the first time, following the below comments
Type ] to bring up the package system (DOLPHYN) pkg > prompt. This indicates that the D
![genx_as_submodule_branch_utilization](https://github.com/macroenergy/DOLPHYN/assets/25573007/9214260f-bcdc-4a76-af7f-ee6013891753)
OLPHYN project was detected. If you see (@v1.8) pkg> as the prompt, then the project was not successfully set.
Type instantiate from the (DOLPHYN) pkg prompt.
Type st to check that the dependencies have been installed. If there is no error, it has been successful.
Type the back key to come back to the julia> prompt.
You should be good to go run a model instance.

![genx_as_submodule_branch_utilization](https://github.com/macroenergy/DOLPHYN/assets/25573007/e2df4e99-6ceb-4317-833f-415ef896a8a8)


