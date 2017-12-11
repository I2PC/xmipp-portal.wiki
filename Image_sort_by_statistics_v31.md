

# !xmipp_image_sort_by_statistics (v3.1)


## Usage

Sorts the input images for identifying junk particles    The program associates to each image four vectors.    One vector is composed by descriptors that encodes the particle shape.    Another two vectors give information about the SNR of the objects.    Finally, the last vector provides information of the particle histogram

These vector are then scored according to a multivariate Gaussian distribution

You can reject erroneous particles choosing a threshold, you must take into account    that it is a zscore.    For univariate and mulivariate Gaussian distributions, 99.

 __Parameters__

$``:            Selfile with input images      $`-o &lt;rootname`&gt;     $`--train &lt;selfile`&gt;     $`--zcut &lt;float`-1&gt;     $`--percent &lt;float`0&gt;     $``:            Add columns also to input[[MetaData]]
## User's comments


