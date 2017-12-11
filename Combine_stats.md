

## Combine Statistics
### Purpose

This program combines the statistics (only average and standard deviation) of several populations. Suppose we have a set of samples from one random variable, population 1, for which we know the mean and variance. Suppose we have a second set of samples with a different mean and variance. We could combine these two, or more, sets as if it were only one set with`N1+N2+...` points. This program returns the average value and standard deviation that we would have measured if all tests were performed at the same time. No assumption is done about the random variable distribution.
### Usage


```

$ combine_stats [N1 avg1+-dev1] [N2 avg2+-dev2] ...


```

N1 is the number of samples in population 1, avg1 is the average value in population 1, and dev1 is the standard deviation value in population 1. Notice that there cannot be any space between the average and the standard deviation. As many population can be introduced as desired.
### Examples and notes

Combine 3 populations:


```

$ combine_stats 30 0.15+-0.05 45 0.17+-0.046 10 0.14+-0.07


```

The result is


```

After combining 85 0.159412+-0.0520961


```

That means that there are 85 samples with 0.159412 as average value and with a standard deviation of 0.0520961.

--[[Main.AlfredoSolano]] - 31 Jan 2007
