


2. Change its permission by typing "chmod +x xmipp_preprocess_A.csh".


```

#!/bin/env csh
#------------------------------------------------------------------------------------------------
# General script (part A) for Xmipp-based pre-processing of single-particles: 
#  - tif2raw conversion, 
#  - downsampling
#  - CTF-estimation on the micrograph (Using Nico Grigorieff's CTFFIND3!!)
#  - particle picking (manually!)
#  - extraction of particles,
#  - phase flipping
#  - normalization
#
# For each file <micrograph>.tif in the working directory, 
#  this script will perform the requested operations below.
# For each micrograph a subdirectory will be created
#
# Author: Sjors Scheres, October 2006
#
#------------------------------------------------------------------------------------------------
# Tiff2Raw
#------------------------------------------------------------------------------------------------
# Set to 1 to perform tiff2raw conversion, 0 for skipping 
set DO_TIF2RAW=0
#------------------------------------------------------------------------------------------------
# Downsampling
#------------------------------------------------------------------------------------------------
# Set to 1 to perform downsampling, 0 for skipping 
# (to prevent errors, perform downsampling at least once, with a factor of 1 or higher)
set DO_DOWN=0
# Downsampling factor 
set DOWN=3
#------------------------------------------------------------------------------------------------
# CTF-estimation
#------------------------------------------------------------------------------------------------
# Set to 1 to perform CTF-estimation, 0 for skipping 
set DO_CTF=0
# Location of CTFFIND3
set CTFFIND="/home/cnbb13/indivi/bin/ctffind3b.exe"
# CTFFIND parameters:
set SAMPLING=7.0      # Scanner sampling (in um)
set KV=200            # Microscope voltage (in kV)
set CS=2.26           # Spherical aberration
set XMAG=50000.0      # Magnification
set AMPCONTR=0.07     # Amplitude Contrast
set WSIZE=128         # Window          (in pix.) (recommended 128)
set MINRES=200.0      # Min. resolution (in Ang.) (recommended 200)
set MAXRES=9.0        # Max. resolution (in Ang.) (recommended 3x1000xDOWNxSAMPLING/XMAG)
set MINFOCUS=5000.0   # Min. defocus    (in Ang.) (recommended 5000)
set MAXFOCUS=100000.0 # Max. defocus    (in Ang.) (recommended 100000)
set STEPFOCUS=500.0   # defocus step    (in Ang.) (recommended 500)
#------------------------------------------------------------------------------------------------
# Particle picking
#------------------------------------------------------------------------------------------------
# This step needs to be performed manually.
# Set to 1 to perform particle picking interactively using xmipp_mark, 0 for skipping 
set DO_MARK=0
# Inside the mark program, save the coordinates (.pos) in the corresponding sub-directories!
# Afterwards, you may use part B of this script to continue your pre-processing
#
#------------------------------------------------------------------------------------------------
#------------------------------------------------------------------------------------------------
# USUALLY YOU DO NOT NEED TO MODIFY ANYTHING BELOW THIS LINE ...
#------------------------------------------------------------------------------------------------
#------------------------------------------------------------------------------------------------
#

rm -f all_ctfs.sel
foreach i (*.tif)

set NAME=$i
set SHORTNAME=`echo $i | sed 's/.tif//g'`
if ( !(-e ${SHORTNAME}) ) mkdir ${SHORTNAME}

#------------------------------------------------------------------------------------------------
# Conversion from TIF to RAW
#------------------------------------------------------------------------------------------------
if (${DO_TIF2RAW}>0) then
  echo "*********************************************************************"
  echo Generating RAW for micrograph: ${NAME}
  xmipp_tiff2raw ${NAME} ${SHORTNAME}/${SHORTNAME}.raw
endif

#------------------------------------------------------------------------------------------------
# Downsampling
#------------------------------------------------------------------------------------------------
set DOWNNAME=`echo "down"${DOWN}"_"${SHORTNAME}`
if (${DO_DOWN}>0) then
  echo "*********************************************************************"
  echo Downsampling ${SHORTNAME}.raw with factor ${DOWN}
  xmipp_downsample -i ${SHORTNAME}/${SHORTNAME}.raw -o ${SHORTNAME}/${DOWNNAME}.raw -Xstep ${DOWN} -kernel rectangle ${DOWN} ${DOWN} -output_bits 32
endif
if ( !(-e ${SHORTNAME}/${DOWNNAME}.raw)) set DOWNNAME=${SHORTNAME}

#------------------------------------------------------------------------------------------------
# CTF-estimation
#------------------------------------------------------------------------------------------------
if (${DO_CTF}>0) then
  echo "*********************************************************************"
  echo Estimating CTF-parameters for micrograph: ${SHORTNAME}/${DOWNNAME}.raw

# Read dimensions of downsampled micrograph from corresponding "raw.inf"
set DIMENSIONX=`cat ${SHORTNAME}/${DOWNNAME}.raw.inf | grep Xdim | awk '{printf("%d",$2)}'`
set DIMENSIONY=`cat ${SHORTNAME}/${DOWNNAME}.raw.inf | grep Ydim | awk '{printf("%d",$2)}'`
set DSTEP=`echo  \($SAMPLING \* $DOWN\) | bc -l`
set SPECTRUM=spectrum_${DOWNNAME}.mrc
rm -f ${SPECTRUM}
# Conversion RAW -> SPI -> MRC
xmipp_raw22spi -i ${SHORTNAME}/${DOWNNAME}.raw -o ${SHORTNAME}/tmp.spi -is_micrograph -f
xmipp_spi22ccp4 -i ${SHORTNAME}/tmp.spi -o ${SHORTNAME}/tmp.mrc
# CTFFIND3 execution
${CTFFIND} << eof > ${SHORTNAME}/ctffind_${DOWNNAME}.log
${SHORTNAME}/tmp.mrc
${SHORTNAME}/${SPECTRUM}
$CS,$KV,$AMPCONTR,$XMAG,$DSTEP
$WSIZE,$MINRES,$MAXRES,$MINFOCUS,$MAXFOCUS,$STEPFOCUS
eof
# Conversion MRC -> SPI 
xmipp_spi22ccp4 -i ${SHORTNAME}/${SPECTRUM} -o ${SHORTNAME}/spectrum_${DOWNNAME}.xmp
rm -f ${SHORTNAME}/tmp.mrc ${SHORTNAME}/${SPECTRUM}
echo "${SHORTNAME}/spectrum_${DOWNNAME}.xmp 1" >>all_ctfs.sel
# Save CTF-parameters in .ctf file
set DFline=`grep "Final Values" ${SHORTNAME}/ctffind_${DOWNNAME}.log`
set DF1=`echo $DFline | awk '{printf("%.2f",$1)}'`
set DF2=`echo $DFline | awk '{printf("%.2f",$2)}'`
set ANG=`echo $DFline | awk '{printf("%.2f",$3)}'`
set nctfparline=`grep -n "CS\[mm\], HT\[kV\], AmpCnst, XMAG, DStep\[um\]" ${SHORTNAME}/ctffind_${DOWNNAME}.log | cut -d : -f 1`
@ nctfparline ++
set ctfparline=`head -n ${nctfparline} ${SHORTNAME}/ctffind_${DOWNNAME}.log | tail -1`
echo $DF1 $DF2 $ANG $ctfparline > ${SHORTNAME}/ctffind_${DOWNNAME}.ctf
cat ${SHORTNAME}/ctffind_${DOWNNAME}.ctf
# Generate Xmipp-style CTF-parameter file:
  set PARAMNAME=`echo ${SHORTNAME}"/"${DOWNNAME}"_ctf.param"`
  rm -f ${PARAMNAME}
  set PP=`echo \( 10000.0 \* $DSTEP \/ $XMAG \) | bc -l `
  set ANGPIX=`printf '%.2f' $PP`
  echo "defocusU=-"${DF1}>>${PARAMNAME}
  echo "defocusV=-"${DF2}>>${PARAMNAME}
  echo "azimuthal_angle="${ANG}>>${PARAMNAME}
  echo "sampling_rate="${ANGPIX}>>${PARAMNAME}
  echo "voltage="${KV}>>${PARAMNAME}
  echo "spherical_aberration="${CS}>>${PARAMNAME}
  echo "Q0=-"{$AMPCONTR}>>${PARAMNAME}
  echo "K=1.">>${PARAMNAME}
endif

echo "done pre-processing "${SHORTNAME}" ..."
end
echo "done pre-processing all\!"
#------------------------------------------------------------------------------------------------
# Visualize CTFs
#------------------------------------------------------------------------------------------------
xmipp_show -sel all_ctfs.sel &
#------------------------------------------------------------------------------------------------
# Particle picking
#------------------------------------------------------------------------------------------------
if (${DO_MARK}>0) then
foreach i (*.tif)
  set SHORTNAME=`echo $i | sed 's/.tif//g'`
  set DOWNNAME=`echo "down"${DOWN}"_"${SHORTNAME}`
  if ( !(-e ${SHORTNAME}/${DOWNNAME}.raw)) set DOWNNAME=${SHORTNAME}
  echo "*********************************************************************"
  echo Marking micrograph ${SHORTNAME}/${DOWNNAME}.raw
  cd ${SHORTNAME}/
    xmipp_mark -i ${DOWNNAME}.raw
  cd ..
  echo done marking ${SHORTNAME}/${DOWNNAME}" ..."
end
echo "done marking all\!"
endif



```

-- [[Main.SjorsScheres]] - 06 Mar 2007
