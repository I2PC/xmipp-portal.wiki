
<h1 align="center">CTF estimation</h1>

The most common use of the CTF estimation process is to compute the CTF of a whole micrograph. This is done by the program [[Assign_CTF]].ThisProgramCanAlsoEstimateTheCTFOfAParticularProjectionOrRegion(inThisWay,DefocusChangesDueToTiltingAreTakenIntoAccount).InThisTrickWeWillExplainOnlyHowToEstimateTheCTFOfAWholeMicrograph(assumingNoTilt).ForEstimatingTheCTFOfTiltedMicrographs,Please,ReferToTheHelpPageOf[[Assign_CTF]].

Let's say we have a micrograph called micrograph.raw and its corresponding .inf file (If you are not yet in this stage, read the documentation of [[Tiff2Raw]]). The steps you need to estimate the CTF are:

----++ Prepare a parameter file for [[Assign_CTF]] A simple file for this can be (in this example we will assume that this file is called 1691_assign_CTF.prm)


```

# Assign CTF parameters
image=1691.raw
selfile=1691.raw.Common.sel
picked=1691.raw.Common.pos

N_horizontal=512
particle_horizontal=128
micrograph_averaging=yes
periodogram=yes

# CTF parameters
voltage=200
spherical_aberration=2
sampling_rate=3.27
defocusU=-5000


```

----++ Estimate the CTF


```

$ xmipp_assign_CTF -i 1691_assign_CTF.prm


```

----++ Look at your model


```

$ xmipp_show -ctf 1691.ctfmodel &


```

You can also see the enhaced version of the model by right-clicking on the model and selecting "Enhance PSD" (see [[Enhance_PSD]]).

----++ Correct if necessary the estimate For doing so open the micrograph with [[Mark]],RightClickOnTheCTFModelAndChooseTheOption"RecomputeCTF".ToOpen[[Mark]] with this possibility you have to inform it about the command with which you computed the CTF.


```

$ xmipp_mark -i 1691.raw -ctf 1691_assign_CTF.prm


```

-- [[Main.CoSS]] - 05 Feb 2007
