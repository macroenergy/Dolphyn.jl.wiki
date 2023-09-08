You may have some initial problems switching to this branch as it requires a slightly different process than usual.

# Installing the new main branch

## If you are using GitHub Desktop

Installing the submodule should work automatically when you pull the branch.

If not, I'd recommend deleting and re-cloning the entire DOLPHYN repository.

## If you are using GitHub via your terminal / command line

### If you are doing a fresh install

In your top-level folder where you want to place DOLPHYN or DOLPHYN-DEV, run:

-	<code>git clone --recurse-submodules https://github.com/macroenergy/DOLPHYN</code>

### If you are working from an existing project:

In your top-level folder (generally DOLPHYN or DOLPHYN-DEV), run:

-	<code>git pull</code>
-	<code>git checkout main</code>
-	<code>cd src/GenX</code>
-	<code>git submodule init</code>
-	<code>git submodule update</code>

# Using DOLPHYN with the new main branch

## Renaming your DOLPHYN directory
DOLPHYN is now set up as an official Julia module, called DOLPHYN. That should make it much easier to set up environments and use in the future. However, it may help to rename your top-level directory to "DOLPHYN" to help Julia parse the new structure most easily.

## Setting up the Julia environment
You no longer need to run <code>JulEnv.hl</code> to set up the DOLPHYN environment

### First time running DOLPHYN

In your command terminal (not the Julia REPL), navigate to your DOLPHYN folder then run the following commands:

- <code>julia --project=.</code>
- <code>]</code>
- <code>instantiate</code>
- <code>build Gurobi</code> (if you plan to use Gurobi)

You can now press backspace to exit the Julia package manager and start using DOLPHYN

### Second+ time running DOLPHYN

In your command terminal (not the Julia REPL), navigate to your DOLPHYN folder then run the following commands:

- <code>julia --project=.</code>
