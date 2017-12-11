

# !xmipp_tomo_remove_fluctuations (v3.0)


## Usage

Remove the flickering in a tilt series. This is a phenomenon rather     common in X-ray microscopy. For doing so, a low-pass filter of a given     frequency (normalized to 0.5) is applied across the time series, i.e., a     line is formed with all the lines at the same position along the tilt series.     This time series is the filtered and put back into the tilt series.

 __Parameters__

$``:            Input images (selfile or stack)      $``:            Output stack      $`--lpf &lt;f`0.25&gt;
## User's comments


