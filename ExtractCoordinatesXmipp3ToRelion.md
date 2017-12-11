



```

#!/bin/bash

while read line; do
	Nelements=`echo $line | wc | awk -F " " '{printf $2 }'`
	if [ $Nelements -eq 19 ];
	then
	plate=`echo $line | awk -F " " '{printf $2 "\n"}'`
	platename=`basename $plate .mrc`
	filename=$platename"_manual.star"
	
	xcoord=`echo $line | awk -F " " '{printf $3 "\n"}'`
      	ycoord=`echo $line | awk -F " " '{printf $4 "\n"}'`

		if [ -f $filename ];
		then
			printf "%12.6f" $xcoord | sed 's|,|.|' 		>> $filename
			printf " " 					>> $filename
			printf "%12.6f\n" $ycoord | sed 's|,|.|' 	>> $filename
		else
 			echo "" >> $filename
			echo "data_"  >> $filename
			echo ""  >> $filename
			echo "loop_"  >> $filename
			echo "_rlnCoordinateX #1"  >> $filename
			echo "_rlnCoordinateY #2"  >> $filename
			printf "%12.6f" $xcoord | sed 's|,|.|' 		>> $filename
			printf " " 					>> $filename
			printf "%12.6f\n" $ycoord | sed 's|,|.|' 	>> $filename
			
  			
		fi
	fi

done < $1


```
