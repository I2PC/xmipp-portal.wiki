



```

how to convert ctffind3 CTF estimations into xmipp CTF estimation
1) go to the directory that contains CTFFIND results
2) Execute script: launch.sh
--------------launch.sh------
for file in *.log
do
echo "$file"
echo   "`basename $file .log`.ctfparam"
 
./xmipp-script.com "$file" "`basename $file .log`.ctfparam"
done
-------------xmipp-script.com---------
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
echo "# XMIPP_STAR_1 *"            > $output
echo "#"                           >> $output
echo "data_fullMicrograph"         >> $output
echo " _ctfDefocusU " $DF1           >> $output
echo " _ctfDefocusV " $DF2           >> $output
echo " _ctfDefocusAngle " $ANG    >> $output
echo " _ctfQ0 " $Q0                  >> $output
echo " _ctfVoltage " $KV              >> $output
echo " _ctfSphericalAberration " $CS >> $output
echo " _ctfSamplingRate " $ANGPIX    >> $output
echo " _ctfK 1.0"                    >> $output
echo "converted "$ctffindlog" to "$output" ..."
-----------------
3) Import Micrographs in xmipp
4) modify file microgrphs.xmd by adding an extra column which point towards the param files
  xmipp_metadata_utilities -i micrographs.xmd --fill ctfModel constant '0'
4a) change extension
   xmipp_metadata_utilities -i micrographs.xmd  --operate modify_values "ctfModel=replace(micrograph,'mrc','ctf_param')"
4b) chage path
   xmipp_metadata_utilities -i micrographs.xmd  --operate modify_values "ctfModel=replace(ctfModel,'../Relion_processing_17-02-14_onlyice/','../Ctf-Log-conversion/')"
5) continue with particle picking
REMEMBER: path should be relative to the WORKINGDIR



```

-- [[Main.RobertoMarabini]] - 2014-07-18
