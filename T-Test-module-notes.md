There is a relatively simple calculation for power in for the t test.  However, sample size needs to be determined interactively since there is not a simple calculation.

We might want to use R packages like 

`power.t.test(n = NULL, delta = NULL, sd = 1, sig.level = 0.05,
             power = NULL,
             type = c("two.sample", "one.sample", "paired"),
             alternative = c("two.sided", "one.sided"),
             strict = FALSE, tol = .Machine$double.eps^0.25)`

or

`pwr.t.test(n = NULL, d = NULL, sig.level = 0.05, power = NULL, 
    type = c("two.sample", "one.sample", "paired"),
    alternative = c("two.sided", "less", "greater"))`

Either of these will calculate sample size (n), detectable alternative (d), or power (power) in terms of all the other values.  I'm not sure what is the difference between power.t.test and pwr.t.test.
