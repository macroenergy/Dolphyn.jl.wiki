You may have some initial problems switching to this branch as it requires a slightly different process than usual.
## If you are using GitHub Desktop

Installing the submodule should work automatically.

If you see that the src/GenX folder is empty then in your top-level folder (generally DOLPHYN or DOLPHYN-DEV), run:
-	<code>cd src/GenX</code>
-	<code>git submodule init</code>
-	<code>git submodule update</code>

## If you are using GitHub via your terminal / command line

### If you are doing a fresh install

In your top-level folder (generally DOLPHYN or DOLPHYN-DEV), run:

-	<code>git clone --recurse-submodules https://github.com/macroenergy/DOLPHYN</code>

### If you are working from an existing project:

In your top-level folder (generally DOLPHYN or DOLPHYN-DEV), run:

-	<code>git pull</code>
-	<code>git checkout main</code>
-	<code>cd src/GenX</code>
-	<code>git submodule init</code>
-	<code>git submodule update</code>