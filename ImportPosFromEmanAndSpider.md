

# Import coordinates from Eman or Spider into Xmipp 3.0

In the following tutorial we will assume that you have your micrographs in a directory called [[InputData]], and the .box files (from Eman) or .spi files (from Spider) are somewhere accessible.

The content of a box file looks like:


```

1835	501	125	125	-3
1918	528	125	125	-3


```

while the spi file looks like


```

 ;spi/era   28-OCT-2012 AT 17:26:28   coords/sndc0005.era
 ;          X           Y       PARTICLE NO.   PEAK HT
    1 4   1887.0       565.00       1.0000      0.37059     
    2 4   1965.0       591.00       2.0000      0.36775     


```
## Step 1: Create a Xmipp 3.0 project

Type xmipp in the directory where you want to create the project. Xmipp will ask you if you really want to create a project in there. Type y.
## Step 2: Import your micrographs

Go to Micrographs -&gt; Import and give the path and pattern to your micrographs. Let's say (InputData/*.mrc). Provide the rest of the parameters of the microscope
## Step 3: Screen your micrographs (optional)

Go to Micrographs -&gt; Screen. In this step the CTF is calculated and you will be able to choose which micrographs are worthy to be further analyzed. If you skip this step, you will be able to perform all the image processing workflow except those steps related to CTF correction.
## Step 4: Manual particle picking

Go to Particle Picking -&gt; Manual. Choose the screened micrographs (if you did Step 2) or the imported micrographs (if you did not). Open the picking interface, and close it without picking any particle. Let's say the run of this particle picking is run_001. The corresponding directory where all results are stored is [[ParticlePicking]]/Manual/run_001
## Step 5: Importing particle locations from eman or spider

For each one of the files with coordinates coming from Eman or spider, do:


```

convertCoordinatesFromEmanOrSpider.py spider mic0001_coordinates.spi ParticlePicking/Manual/run_001/extra/mic0001.pos


```

If it is coming from Spider or


```

convertCoordinatesFromEmanOrSpider.py eman mic0001_coordinates.box ParticlePicking/Manual/run_001/extra/mic0001.pos


```

If it is coming from Eman. In the previous example, we presume that in [[InputData]] there is a micrograph called mic0001.mrc (the extension can be any, but it is important that the name of the micrograph (mic0001) matches the pos file (ParticlePicking/Manual/run_001/extra/mic0001.pos)), and that the corresponding coordinate files in spider and eman are called mic0001_coordinates.spi and mic0001_coordinates.box, respectively.

The script convertCoordinatesFromEmanOrSpider.py is one of the attachments of this page (download it to your computer and put it somewhere in the PATH).

Repeat these commands for all the coordinate files you want to import. You may find useful the following bash command


```

for i in *box; do base=`basename $i .box`; convertCoordinatesFromEmanOrSpider.py eman $i $base.pos; done 


```
## Step 6: Manual particle picking (again)

Reopen the run_001 of [[ParticlePicking]] by double clicking on it, and relaunch it with the option "Resume". Now the interface should show all the particles. You may have to adjust the particle box size. Save and exit.
## Attachments



*  [[/convertCoordinatesFromEmanOrSpider.py.txt]]: Script to convert Eman or Spider coordinates into Xmipp 3.0





*  [[/convertCoordinatesFromEmanOrSpider_rmelero.py.txt]]: Script updated by Roberto Melero




