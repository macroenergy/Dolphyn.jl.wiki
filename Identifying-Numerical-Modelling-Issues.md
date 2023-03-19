This wiki describes some useful suggestions to identify numerical issues while running DOLPHYN models. 

# Write Gurobi Log

Writing gurobi logs for all model logs can be useful in identifying issues with your model over the long run, as well as comparing model performance between runs. 

To do so: 

Add the following line to your Run.jl file right after the line where the model is generated (i.e. `EP = generate_model(mysetup, myinputs, OPTIMIZER)`)

`set_optimizer_attribute(EP, "LogFile", "my_log_file.txt")` 

This will create a txt file named my_log_file. 

# Writing and Parsing Model Objective Coefficients 

If Gurobi is reporting a wide-range of numerical objective values, it could be useful to print the objective function to a txt file. The txt file provides coefs and the variables associated with it. This can be acheived if you run this short script after generating your EP model. 

```
open("obj.txt","w") do file
    println(file, EP[:eObj])
end
```

Further, the text file can be hard to decipher. You can utilize this script to parse your coefficient value and variable associated with it using this script. 

```
# Open the input and output files
input_file = open("obj.txt", "r")
output_file = open("output.csv", "w")

# Write the header row to the output file
write(output_file, "Coefficient,Term\n")

# Loop over each line in the input file
for line in eachline(input_file)
    # Split the line by "+" and loop over each term
    for term in split(line, "+")
        # Split the term by whitespace and extract the coefficient and term
        parts = split(strip(term), " ")
        coefficient = parts[1]
        term = parts[2]
        # Write the coefficient and term to the output file
        write(output_file, "$coefficient,$term\n")
    end
end

# Close the input and output files
close(input_file)
close(output_file)
```
