# Running Large LPs on Supercloud
* Parameter tuning and trial & error is recommended by Gurobi. Different problems often have different optimal parameters.
* While there are many parameter to adjust for Gurobi, I have found the following ones to be key:
   * [Method](https://www.gurobi.com/documentation/10.0/refman/method.html): Decides which algorithm to use to solve LP.
     * -1 is automatic setting. Automatic runs multiple algorithms of the model simultaneously, and returns first solution. 
     * 1 (Dual simplex) should be used if there are memory constraints. Not applicable if running on Supercloud. 
     * 2 (Barrier Method) is what I currently use with crossover turned to 0.  
   * [Crossover](https://www.gurobi.com/documentation/10.0/refman/crossover.html): Determines barrier crossover strategy, which is used to push solution towards a corner solution. That is, how the algorithm pushes an interior barrier solution towards a corner. Only relevant when Method is set to 2 (Barrier) 
     * Can be set to -1 to 4. -1 is automatic.  
     * 0 turns off crossover, and saves a lot of time. Good for initial runs, but may sometimes result in suboptimal termination. 
   * [Numerical Focus](https://www.gurobi.com/documentation/10.0/refman/numericfocus.html): Determines numerical precision accuracy through iterations. Useful to tweak if you are encountering numerical issues. 
     * Can be varied between 0, 1, 2, 3. The higher the numerical focus, the more numerically accurate the solver will be, at the expense of time.  
* More resources here: [Parameter Tuning Guidelines for LPs](https://www.gurobi.com/documentation/10.0/refman/continuous_models.html)  





