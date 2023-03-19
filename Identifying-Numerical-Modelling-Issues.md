This wiki describes some useful suggestions to identify numerical issues while running DOLPHYN models. 

# Write Gurobi Log

Writing gurobi logs for all model logs can be useful in identifying issues with your model over the long run, as well as comparing model performance between runs. 

To do so: 

Add the following line to your Run.jl file right after the line where the model is generated (i.e. `EP = generate_model(mysetup, myinputs, OPTIMIZER)`)

`set_optimizer_attribute(EP, "LogFile", "my_log_file.txt")` 

This will create a txt file named my_log_file. 

