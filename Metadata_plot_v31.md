

# !xmipp_metadata_plot (v3.1)


## Usage

Plot some values from metadata.

 __Parameters__

$``:            Input metadata      $``:            Label for X axis data      $``:            Labels list for Y data      $`--title &lt;title`&gt;     $``:            Plot x axis label      $``:            Plot y axis label      $``:            Colors for each plot      $``:            Markers for each plot      $``:            Line style for each plot      $``:            Create histogram with Y data and nbin bins      $`--legend, -l &lt;location`best&gt;        where &lt;location&gt; can be:

* 
  * 
  * 
  * 
  * 
  * 
  * 


## Examples and notes

Simple plot of label "sigmaNoise" from metadata<pre>
xmipp_metadata_plot -i results.xmd -y sigmaNoise
</pre>Additionally take values for X from other label and set title<pre>
xmipp_metadata_plot -i results.xmd -x iterationNumber -y sigmaNoise --title "My figure"
</pre>Plot different labels and select colors:<pre>
xmipp_metadata_plot -i results.xmd -x iterationNumber -y "sigmaNoise sigmaOffset iterationNumber" --title "My figure" --colors "yellow blue green"
</pre>Plot using dots:<pre>
xmipp_metadata_plot -i results.xmd -x iterationNumber          -y "sigmaNoise sigmaOffset iterationNumber"         --title "My figure" --colors "yo bo go"
</pre>Plot using different line styles:<pre>
xmipp_metadata_plot -i results.xmd -x iterationNumber          -y "sigmaNoise sigmaOffset iterationNumber"         --title "My figure" --colors "yellow-- blue. green.."
</pre> Colors, markers and style lines are described here:&nbsp;<a href="http://matplotlib.sourceforge.net/api/pyplot_api#matplotlib.pyplot.plot">http://matplotlib.sourceforge.net/api/pyplot_api#matplotlib.pyplot.plot</a>
## User's comments


