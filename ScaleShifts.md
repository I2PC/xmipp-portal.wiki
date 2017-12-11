


#!/bin/sh # scale shift values from previous xmipp_projection_matching # after changing mgraph downsampling

INPUT=$# case $INPUT in # if not enough data show help  0|1|2|3) echo "$0 original_doc_file_name new_doc_file_name original_downsampling_factor new_downsampling_factor"            echo "Please notice that you may need to further edit your new docfile,"           echo "for example to change absolute image path"           exit ;;  *) esac

inputdocfile=$1 outputdocfile=$2 echo "Reading from aligndocfile $inputdocfile" echo "Writing in outputdocfile $outputdocfile" echo "Scaling shifts with factor $3/$4"

# shifts are in cols 6 and 7; 10 cols in total

# just dump first line as is -- THIS LINE MUST BE THERE head -1 $inputdocfile > $outputdocfile # notice that it is important to have a blnak space before the ';' in the lines containing the image name cat $inputdocfile | awk '{if ($2==8) {printf " s\n", name1, name2; printf "    "; print $1,$2,$3,$4,$5,$6*'$3'/'$4',$7*'$3'/'$4',$8,$9,$10}; name1= $1; name2= $2  }' >> $outputdocfile

</pre>

-- [[Main.CarmenSanMartin]] - 26 Nov 2008
