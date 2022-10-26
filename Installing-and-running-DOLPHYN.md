# Setting up DOLPHYN on your local device

## Download Julia

Download Julia v1.6.7 for your operating system from [https://julialang.org/downloads/](https://julialang.org/downloads/).

It is also fine to download a version of Julia 1.7.x, but DOLPHYN does not currently work with Julia v1.8 or later.

If given the option during installation, add Julia to your computer's PATH. This will allow you to start Julia directly from the command line.

## Clone the relevant GitHub repository onto your local device. 

You can do this directly from the GitHub page using the _code_ button highlighted in the picture below. While you can download the ZIP file and control the repository directly using git command, we recommend downloading and using GitHub Desktop to manage your repositories.

![download_code](https://user-images.githubusercontent.com/1452357/198100220-a5e5708c-7380-466e-aa7d-2f1e3275c7a4.png)

## Download Visual Studio Code (or your preferred coding IDE)

We recommend using VS Code as it has useful extensions for working in Julia and with GitHub. This walk-through will assume you are using VS Code.

In VS Code, go to the 'Extensions' tab on the left-hand side, search for the Julia extension, and install it.

## Download the Gurobi and / or HiGHS solvers

DOLPHYN sets up macro-energy optimization problems, but the underlying mathematical problem is solved using a dedicated mathematical solver.

HiGHS is a free open-source solver which can be downloaded from: [https://highs.dev/](https://highs.dev/)

Gurobi is a commercial solver which requires either a free academic license or paid commercial license. You should download the latest version of the Gurobi Optimizer from:[https://www.gurobi.com/downloads/gurobi-software/](https://www.gurobi.com/downloads/gurobi-software/)

When installing either solver, add the software to your computers PATH during installation.

### Downloading Gurobi and getting an academic license

1.   Create an academic account on their [website](https://pages.gurobi.com/registration) and click on the link sent to your email

2.   Create a password and log in

3.   Navigate to their [software downloads page](https://www.gurobi.com/downloads/gurobi-software/) and download the latest version

4.   Install Gurobi Optimizer onto your device. If you do not use the default location, you will have to take additional steps later.

5.   Navigate to their [academic license page](https://www.gurobi.com/downloads/end-user-license-agreement-academic/) and request an academic license.
 It should show up at the bottom of the page and begin with: grbgetkey

6.   Open terminal and paste the academic license in. A message similar to the following should show up.

`info  : grbgetkey version 9.1.2, build v9.1.2rc0`

`info  : Contacting Gurobi license server...`

`info  : License file for license ID XXXXXX was successfully retrieved`

`info  : License expires at the end of the day on YYYY-MM-DD`

`info  : Saving license file...`

`In which directory would you like to store the Gurobi license file?`

`[hit Enter to store it in /Users/name]:`

7.   Save the file in whichever directory you want, taking note of the location. If you do not use the default location, you will have to take additional steps later.

You can only install a license on one computer and it is not transferable. However, you can request unlimited licenses. If you need to reinstall a license on a computer, you can find all your active licenses here: [https://www.gurobi.com/downloads/licenses/](https://www.gurobi.com/downloads/licenses/)

If you used a non-default location for Gurobi or the license file, you will need to set permanent environment variables so that Julia can find them. The method to do so depends on your operating system, but there are many guides online. On a MacOS or Linux-based system you will have to edit your .bash_profile or .bash_rc file, while on Windows you can find the interface by searching for `Edit the system environment variable' in the search bar. 

In either case you must set:

8.   GRB_LICENSE_FILE = _The location of your Gurobi license file_, e.g. C:\gurobi950\gurobi.lic on my PC

9.   GUROBI_HOME = _The location of your Gurobi bin folder_, e.g. C:\gurobi950\win64 on my PC

## Open DOLPHYN folder in VS Code

In VS Code, use the 'Explorer' tab on the left or the 'File' dropdown menu to select 'Open Folder', navigate to the cloned GitHub repository on your local device and open it.

Use the 'Terminal' dropdown menu and select 'New Terminal' to open a new command terminal.

You should now see the screen in the Figure below.

![initial_terminal](https://user-images.githubusercontent.com/1452357/198109056-f9058350-0166-4797-a72a-c6d9269359a1.png)

## Download the Julia packages necessary to run DOLPHYN

In the VS Code terminal, type `julia` and hit Enter to start a Julia interactive session (aka REPL).

Alternatively, you can run the Julia application to start a terminal, and then navigate the your GitHub repository using the change directory command:

`cd("...the path to your repo.../DOLPHYN-dev/Example_Systems/SmallNewEngland/ThreeZones")`

If working in VS Code, you should see a screen like this:

![julia_start](https://user-images.githubusercontent.com/1452357/198109132-113e8f94-1bfe-4285-8015-2ecaf0f68202.png)

The `julenv.jl` file will create the DOLPHYN environment and install the necessary Julia packages. Run it by typing:

`julia> include("julenv.jl")`

This step my take 5 - 10 minutes depending on your computer and internet connection.

In the future, you can automatically load this environment by starting the Julia REPL using: `julia --project=DOLPHYNJulEnv`

After the setup has completed, you should now see a screen like the one below. 

To check that the packages have installed correctly, you can open the Julia package manager by entering:

`julia> ]`

Importantly, the title to the left of your terminal input should now read `(DOLPHYNJulEnv) pkg`. To check the packages enter:

`(DOLPHYNJulEnv) pkg> status`

The packages and versions should match those given in `julenv.jl`.

![julenv_created](https://user-images.githubusercontent.com/1452357/198112511-03b1daf1-21de-4ed2-a3da-bc2cb8ab065c.png)

## Running your first example

Exit the package manager by hitting your backspace key. Then, navigate to one of the example systems, e.g.:

`julia> cd("Example_Systems/SmallNewEngland/ThreeZones")`

Use the `Run.jl` file to run the case:

`julia> include("Run.jl")`

![run_case](https://user-images.githubusercontent.com/1452357/198113284-883797e6-2027-473b-8dc3-dc260ac973d9.png)

After DOLPHYN has completed, you will have a new `Results` folder in the same folder as `Run.jl`.

![run_finish](https://user-images.githubusercontent.com/1452357/198113564-fe9a4967-d791-452d-8858-5706757be5c2.png)



# Running DOLPHYN on SuperCloud

1. Open src/time_domain_reduction/time_domain_reduction.jl and src/DOLPHYN.jl in your local device’s DOLPHYN folder; delete/comment the following line in both files:

`using Documenter`

2. In any Run.jl files you need to use, make sure to delete or comment-out the lines:

`environment_path = "../../../package_activate.jl"`

`include(environment_path)`

3. Open terminal and upload your local device’s DOLPHYN folder into SuperCloud

`scp -r <local device file path for DOLPHYN> <user>@txe1-login.mit.edu:<SuperCloud destination file path>`

4. Log into SuperCloud and check if the files were uploaded

`ssh <user>@txe1-login.mit.edu`

`cd <SuperCloud destination file path>`

`ls`

5. Check if a Julia v1.6 module is available in SuperCloud; download if not available

`module avail`

6. Install and build Gurobi

`wget https://packages.gurobi.com/9.1/gurobi9.1.2_linux64.tar.gz`

`tar -xzf gurobi9.1.2_linux64.tar.gz`

`module load julia/<version of 1.6 in SuperCloud>`

`julia`

`julia> ENV["GUROBI_HOME"] = "/home/gridsan/<user>/gurobi912/linux64"`

`julia> import Pkg`

`julia> Pkg.add("Gurobi")`

`julia> Pkg.build("Gurobi")`

7. Test Gurobi

`julia> using Gurobi`

`julia> using JuMP`

`julia> Model(optimizer_with_attributes(Gurobi.Optimizer))`

8. Check what packages are in Julia and add or update them according to the versions specified:

`julia> include("julenv.jl")

`julia> Pkg.status()`

9. In the future, you can activate the DOLPHYNJulEnv environment from the root DOLPHYN directory by starting Julia using:

`julia --project=DOLPHYNJulEnv`

or 

`julia`

`julia> ]`

`(@v1.6) activate DOLPHYNJulEnv`

Use your backspace key to exit the package manager

10. Run your scenario

`julia> exit()`

`cd ..`

`LLsub Run.sh`

# SuperCloud Notations

To send files to supercloud
* scp -r (source file path) <user>@txe1-login.mit.edu:<dest>
* include Run.jl

To run files
* ssh <user>@txe1-login.mit.edu
* cd <scenario directory containing Run.sh file>
* LLsub Run.sh

Check on job
* LLstat
* emacs test.err and/or test.out 

Other functions:
* dir or ls (see what is in directory)





































