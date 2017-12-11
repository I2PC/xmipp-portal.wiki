


2. Change its permission by typing "chmod +x xmipp_preprocess_B.csh".


```

#!/bin/env csh
#------------------------------------------------------------------------------------------------
#
# General script (part B) for Xmipp-based pre-processing of single-particles: 
#  - extraction of particles
#  - phase flipping
#  - normalization
#
# It is assumed that you have already run part A of this script,
#  and that you have picked the particles for each micrograph
#
# Author: Sjors Scheres, October 2006
#
# Downsampling factor used in part A of this script
set DOWN=1            
#------------------------------------------------------------------------------------------------
# Extract particles
#------------------------------------------------------------------------------------------------
# Set to 1 to extract particles from micrograph, 0 for skipping 
set DO_EXTRACT=0
# Name for output selfile
set OUTSELFILE="all_images.sel"
# Directory for extracted images (will be created if it does not exist yet)
# It is recommend to use the absolute path name
set IMAGEDIR="/home/student1/proteinA/images"
# Extension for the picked coordinates file (usually "raw.Common.pos")
#   (these files are assumed to be in the corresponding subdirectories!)
set POS="raw.Common.pos"
# Dimension of the particles to extract (in pix.)
set SIZE=64
#------------------------------------------------------------------------------------------------
# Re-scaling
#------------------------------------------------------------------------------------------------
# Set to 1 to perform re-scaling, 0 for skipping
set DO_RESCALE=0
# Dimension of the re-scaled particles (in pix.)
set RESCALE_SIZE=64
#------------------------------------------------------------------------------------------------
# Normalization
#------------------------------------------------------------------------------------------------
# Set to 1 to perform (NewXmipp-type) normalization, 0 for skipping
set DO_NORM=0
# Radius for background circle definition (in pix.)
# Pixels outside this circle are assumed to be noise and their stddev is set to 1.
set BG_RAD=30
# Set to 1 to subtract a ramp from the background (recommended), 0 for constant background
set USE_RAMP=1
# Set to 1 to remove black dust particles, 0 for skipping
set REMOVE_BLACK_DUST=0
# Set to 1 to remove white dust particles, 0 for skipping
set REMOVE_WHITE_DUST=0
#------------------------------------------------------------------------------------------------
# Phase correction
#------------------------------------------------------------------------------------------------
# Set to 1 to perform phase flipping, 0 for skipping
set DO_FLIP=0
#------------------------------------------------------------------------------------------------
# Sort junk
#------------------------------------------------------------------------------------------------
# Set to 1 to perform a sorting from most common to least common (i.e. junk) particles
set DO_SORT=0
#
#------------------------------------------------------------------------------------------------
#------------------------------------------------------------------------------------------------
# USUALLY YOU DO NOT NEED TO MODIFY ANYTHING BELOW THIS LINE ...
#------------------------------------------------------------------------------------------------
#------------------------------------------------------------------------------------------------
#
rm -f ${OUTSELFILE}

foreach i (*.tif)

set NAME=$i
set SHORTNAME=`echo $i | sed 's/.tif//g'`
set DOWNNAME=`echo "down"${DOWN}"_"${SHORTNAME}`
if ( !(-e ${SHORTNAME}/${DOWNNAME}.raw)) set DOWNNAME=${SHORTNAME}
#------------------------------------------------------------------------------------------------
# Particle extraction
#------------------------------------------------------------------------------------------------
if (${DO_EXTRACT}>0) then
  if ( !(-e ${IMAGEDIR}) ) mkdir ${IMAGEDIR}
  if ( !(-e ${IMAGEDIR}/${SHORTNAME}) ) mkdir ${IMAGEDIR}/${SHORTNAME}
  if (-e ${SHORTNAME}/${DOWNNAME}.${POS}) then
    echo "*********************************************************************"
    echo Extracting particles from micrograph: ${SHORTNAME}/${DOWNNAME}.raw
    xmipp_scissor -i ${SHORTNAME}/${DOWNNAME}.raw -pos ${SHORTNAME}/${DOWNNAME}.${POS} -root ${IMAGEDIR}/${SHORTNAME}/${SHORTNAME}_ -Xdim ${SIZE} |grep "corresponding image is set to blank"> ${SHORTNAME}/scissor.log
# Remove blank images from the selfile
    set nrl = `wc -l ${SHORTNAME}/scissor.log |awk '{print $1}'`
    echo "Removed "${nrl}" particles from selfile because they were too near to the border"
    grep -v "\-1" ${DOWNNAME}.raw.sel > t; mv -f t ${DOWNNAME}.raw.sel
  endif
endif
if (-e ${DOWNNAME}.raw.sel) cat ${DOWNNAME}.raw.sel >> ${OUTSELFILE}

#------------------------------------------------------------------------------------------------
# Re-scaling
#------------------------------------------------------------------------------------------------
if (${DO_RESCALE}>0) then
  echo "*********************************************************************"
  echo Re-scaling images: ${DOWNNAME}.raw.sel
  xmipp_scale -i ${DOWNNAME}.raw.sel -xdim ${RESCALE_SIZE}
endif

#------------------------------------------------------------------------------------------------
# Normalization
#------------------------------------------------------------------------------------------------
if (${DO_NORM}>0) then
  echo "*********************************************************************"
  echo Normalizing images: ${DOWNNAME}.raw.sel
  set ADD_PARAMS=""
  if (${USE_RAMP}>0) then
    set ADD_PARAMS=`echo ${ADD_PARAMS}" -method Ramp"`
  endif
  if (${REMOVE_BLACK_DUST}>0) then
    set ADD_PARAMS=`echo ${ADD_PARAMS}" -remove_black_dust"`
  endif  
  if (${REMOVE_WHITE_DUST}>0) then
    set ADD_PARAMS=`echo ${ADD_PARAMS}" -remove_white_dust"`
  endif  
  xmipp_normalize -i ${DOWNNAME}.raw.sel -background circle ${BG_RAD} ${ADD_PARAMS}
endif

#------------------------------------------------------------------------------------------------
# Phase correction
#------------------------------------------------------------------------------------------------
if (${DO_FLIP}>0) then
  echo "*********************************************************************"
  echo Flipping phases for images: ${DOWNNAME}.raw.sel
  xmipp_correctphase -i ${DOWNNAME}.raw.sel -ctf ${SHORTNAME}/${DOWNNAME}_ctf.param
endif

echo "done "${SHORTNAME}" ..."
end

#------------------------------------------------------------------------------------------------
# Sort junk
#------------------------------------------------------------------------------------------------
if (${DO_SORT}>0) then
  echo "*********************************************************************"
  echo Sorting all images to identify junk particles
  xmipp_sort_junk -i ${OUTSELFILE} 
  xmipp_show -sel sort_junk.sel
endif

echo "done all\!"




```

-- [[Main.SjorsScheres]] - 06 Mar 2007
