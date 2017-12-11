

# !xmipp_classify_analyze_cluster (v3.0)


## Usage

Score the images in a cluster according to their PCA projection    It is assumed that the cluster is aligned as is the case of the output of [[CL2D]] or [[ML2D]]

 __Parameters__

$``:            metadata file  with images assigned to the cluster      $``:            output metadata      $`--ref &lt;img`&gt;     $``:            write the average (image 1), standard deviation (image 2)   and basis of the PCA in a stack      $`--NPCA &lt;dim`2&gt;     $`--iter &lt;N`10&gt;     $`--maxDist &lt;d`3&gt;     $``:            Don't use a circular mask
## Examples and notes

<pre>
xmipp_classify_analyze_cluster -i images.sel --ref referenceImage.xmp -o sortedImages.xmd --basis basis.stk
</pre>
## User's comments


