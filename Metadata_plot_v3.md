

# !xmipp_metadata_plot (v3.0)


## Usage

Plot some values from metadata.

 __Parameters__

$``:            Input metadata      $``:            Label for X axis data      $``:            Labels list for Y data      $`--title &lt;title`&gt;     $``:            Plot x axis label      $``:            Plot y axis label      $``:            Colors for each plot      $``:            Create histogram with Y data and nbin bins
## Examples and notes

Simple plot of label "sigmaNoise" from metadata<pre>
xmipp_metadata_plot -i results.xmd -y sigmaNoise
</pre>Additionally take values for X from other label and set title<pre>
xmipp_metadata_plot -i results.xmd -x iterationNumber -y sigmaNoise --title "My figure" 
</pre>Plot different labels and select colors:<pre>
xmipp_metadata_plot -i results.xmd -x iterationNumber -y "sigmaNoise sigmaOffset iterationNumber" --title "My figure" --colors "yellow blue green"
</pre>Plot using dots:<pre>
xmipp_metadata_plot -i results.xmd -x iterationNumber          -y "sigmaNoise sigmaOffset iterationNumber"         --title "My figure" --colors "yellowo blueo greeno"
</pre>Plot using different line styles:<pre>
xmipp_metadata_plot -i results.xmd -x iterationNumber          -y "sigmaNoise sigmaOffset iterationNumber"         --title "My figure" --colors "yellow-- blue. green.."
</pre> Colors, markers and style lines are described here:&nbsp;<a href="http://matplotlib.sourceforge.net/api/pyplot_api#matplotlib.pyplot.plot">http://matplotlib.sourceforge.net/api/pyplot_api#matplotlib.pyplot.plot</a>
## User's comments


