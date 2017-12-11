



```

#!/usr/bin/env csh
set ctffindlog = $1
set output = $2
#
set DFline=`grep "Final Values" ${ctffindlog}`
set DF1=`echo $DFline | awk '{printf("%.2f",-$1)}'`
set DF2=`echo $DFline | awk '{printf("%.2f",-$2)}'`
set ANG=`echo $DFline | awk '{printf("%.2f",$3)}'`
set nctfparline=`grep -n "CS\[mm\], HT\[kV\], AmpCnst, XMAG, DStep\[um\]" ${ctffindlog} | cut -d : -f 1`
@ nctfparline ++
set ctfparline=`head -n ${nctfparline} ${ctffindlog} | tail -1`
set CS=`echo $ctfparline | awk '{printf("%.2f",$1)}'`
set KV=`echo $ctfparline | awk '{printf("%.2f",$2)}'`
set Q0=`echo $ctfparline | awk '{printf("%.2f",-$3)}'`
set XMAG=`echo $ctfparline | awk '{printf("%.2f",$4)}'`
set DSTEP=`echo $ctfparline | awk '{printf("%.2f",$5)}'`
set ANGPIX=`echo "10000.0 * $DSTEP / $XMAG" | bc -l | awk '{printf("%.2f",$1)}'`
echo "defocusU= " $DF1            > $output
echo "defocusV= " $DF2           >> $output
echo "azimuthal_angle= " $ANG    >> $output
echo "Q0= " $Q0                  >> $output
echo "voltage=" $KV              >> $output
echo "spherical_aberration=" $CS >> $output
echo "sampling_rate=" $ANGPIX    >> $output
echo "K= 1.0"                    >> $output
echo "converted "$ctffindlog" to "$output" ..."


```

-- [[Main.SjorsScheres]] - 12 Dec 2007
