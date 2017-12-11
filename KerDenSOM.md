

## classify_kerdensom

(syntaxis changed as of version 1.2)
### Purpose

 [[KerDenSOM]] stands for "Kernel Probability Density Estimator Self-Organizing Map". It maps a set of high dimensional input vectors into a two-dimensional grid. For more information, please see the following reference:


```

A Novel Neural Network Technique for Analysis and Classification of EM Single-Particle Images
A. Pascual-Montano, L. E. Donate, M. Valle, M. Bárcena, R. D. Pascual-Marqui, J. M. Carazo 
Journal of Structural Biology, Vol. 133, No. 2/3, Feb 2001, pp. 233-245 


```

 __Parameters__

* `` The input file should be a text file with each row representing the data items and each column representing the variables. It should have the following format: <verbatim>

3 1000 12 34 54 -12 45 76 ... 32 45 76 </verbatim>    The first line indicates the dimension of the vectors (in this case 3) and the number of vectors (in this case 1000).  Please note that vector components (variables) are separated by empty spaces. Additionally, the last column can also be used as a label for the vector. Example:


```

3 1000
12 34 54     labelA
-12 45 76   labelB
...
32 45 76     labelN 
   

```



* `` This parameter will set the base name for the generated output files.[[KerDenSOM]] produces several files with different information and all of them will use this name but with different extensions. The generated files will be:
  * `[basename].cod` resulting code vectors. The generated code vectors also follows the same format as the input data, except that a few extra information is also stored in the first line of the file. Example: <verbatim>

3 rect 10 7 gaussian 11 31 52     labelA -10 43 71    labelB ... 29 39 71     labelN       </verbatim>       The first line first indicates the dimension of the vectors (in this case 3), the topology of the map (in this case rectangular), the XY dimension (in this case 10x7) and the "gaussian" label that is only there to be fully compatible with the Kohonen's SOM_PAK[[Http://www.cis.hut.fi/research/som_lvq_pak.shtmlPackage]]

* 
  * `[basename].inf` Information file about the parameters used and the resulting Kernel width and quantification error. It will look like this: <verbatim>

Kernel Probability Density Estimator SOM algorithm Input data file : test.dat Code vectors output file : test.cod Whole codebook output file : test.cbk Algorithm information output file : test.inf Number of feature vectors: 93 Number of variables: 3 Horizontal dimension (Xdim) = 10 Vertical dimension (Ydim) = 7 Input data not normalized Rectangular topology Gaussian Kernel function Initial smoothness factor (reg0) = 1000 Final smoothness factor (reg1) = 100 Deterministic annealing steps = 10 Total number of iterations = 200 Stopping criteria (eps) = 1e-07 Final Sigma = 0.272525 Quantization error : 0.3627        </verbatim>

* 
  * `[basename].his` Information about the number of input vectors assigned to each code vector. It is like an histogram of the resulting code vectors. The file contains two columns: the first column is the number of the code vector and the second column is the number of input vectors assigned to it
  * [basename].err= Average quantization error for each code vector. The file contains two columns, the first column is the number of the code vector and the second column is the average quantization error for each codevector
  * [basename].vs= Original input vectors assigment for each code vector (contains the classification information)
  * [basename].LCurveInfo= Information about each deterministic annealing step. KerDenSOM uses several deterministic annealing steps in order to find an optimum value for the regularization parameter and in order to reach a global maximum of the functional it optimizes. This implies that the algorithm will run several times and it will produce several sets of codevectors, histogram, and average error quantization files. This file will store information for each deterministic annealing step. The information is the following:
    * _File_ The deterministic annealing step.
    * _Regularization_ The smoothness  parameter.
    * _Functional_ The value of the functional (cost function) evaluated at this step.
    * _Sigma_ Estimated Kernel width. <verbatim>

File, Regularization, Functional, Sigma 0, 5, 829.9, 10.7224 1, 1.05737, 698.152, 2.40233 2, 0.223607, 570.391, 0.632408 3, 0.0472871, 483.438, 0.196639 4, 0.01, 464.454, 0.102481           </verbatim>          IMPORTANT NOTE:  When deterministic annealing is used, the best step is selected automatically and the best resulting codevectors are saved in`basename.cod`, so no user's interaction is needed.<br>When deterministic annealing is used, a set of resulting codevectors, histogram and average error quantization files are going to be generated for each run. All of them will have the following file name:

* 
  * 
    * `[basename]_[number of step].inf` Information file about the parameters used and the resulting Kernel width and quantification error for each step
    * `[basename]_[number of step].cod` Code vectors for each step
    * `[basename]_[number of step].his` Histogram file for each step
    * `[basename]_[number of step].err` Average vector quantization file for each step
    * `[basename]_[number of step].vs` Code vectors assignments for each step
* `` The input code vectors file. This parameter is optional and it is useful when the code vectors are going to be initialized with a set of predefined values. Usually when a several runs of the algorithm are going to be used and the output of one run is going to be used as input to the next one
* `` Save a file for each code vector with a list of the input items that were assigned to it. It will generate a file for each codevector containing a list of the indexes of the input vectors assigned to it. Example: If a 10x7 map is used, then 70 files named`[basename].[Codevector Index])` (`[basename].0`,`[basename].1`, etc) will be generated.
* `` Horizontal size of the map
* `` Vertical size of the map
* `` Rectangular Topology (Default)
* `` Hexagonal Topology. The following picture will help in inderstanding the differences between both topologies and the map axis convention: <verbatim> Xdim is ------> HEXAGONAL: O O O O O O O O O

O O O & & & O O O  O O & @ @ & O O O O O & @ + @ & O O  O O & @ @ & O O O O O O & & & O O O  O O O O O O O O O

RECTANGULAR:  O O O O O O O O O  0 O O O & O O O O  O O O & @ & O O O  O O & @ + @ & O O  O O O & @ & O O O  O O O O & O O O O  O O O O O O O O O      </verbatim>

* `` Gaussian Kernel Function (default)
* `` t-Student  Kernel Function
* `` If tStudent is used, then it provides the degrees of freedom (Default = 3)
* `` This parameter will set the number of iterations used in the algorithm. By default 200 is used
* `` Stopping criteria. This means that the algorithm will stop when the sigma value (kernel width) doesn't vary more than eps between iterations or when the number of iteration steps are reached. By default a value of 1e-7 is used
* `` If this parameter is used (by default is not used) the input data will be normalized
* `` Information level while running:
  * `` No information (default)
  * `` Progress bar with the elapsed time and estimated time to finish
  * `` Code vectors changes between iterations
* `` Number of deterministic annealing steps. By default 10 is used
* `` Initial smoothness factor (Default = 5)
* `` Final smoothness factor (Default = 0.01)



If deterministic annealing steps are used, then the for each step a different regularization factor (smoothness) is used, varying from`reg0` down to`reg1`. This will allow the selection of the "best" regularization factor as explained above. If no deterministic annealing steps are used (`steps`0= or`steps`1=), then, the algorithm will only produce one run and`reg0` is going to be used as smoothness value.

Additionally, if (`steps`0= or`steps`1=) and`reg0`0= (no smoothness) is set, then the[[KerDenSOM]] algorithm reverts into the Kernel c-Means algorithm, which is nothing more than a clustering technique without any topology constraints.
### Examples and notes

__Example 1: Maps a set of data stored in "test.dat" file into a 10x7 rectangular map__


```

$ classify_kerdensom -i test.dat -o test -xdim 10 -ydim 7


```

In this case the following parameters are set by default:


```

Input data file : test.dat
Output file name : test
Horizontal dimension (Xdim) = 10
Vertical dimension (Ydim) = 7
Rectangular topology
Initial smoothness factor (reg0) = 5
Final smoothness factor (reg1) = 0.01
Gaussian Kernel function
Deterministic annealing steps = 10
Total number of iterations = 200
Stopping criteria (eps) = 1e-07
verbosity level = 0
Do not normalize input data


```

So, we are going to generate an 10x7 (`-xdim 10` and`-ydim 7`) output map using 10 deterministic annealing steps (`-steps 10`) varying the regularization factor from 5 (`-reg0 5`) down to 0.01 (`-reg1 0.01`) in order to determine the best regularization factor (smoothness). A rectangular topology is going to be used (`-rect`). A gaussian kernel function is used for the Kernel-density estimator (`-gaussian`). The algorithm will stop when the sigma value (kernel width) doesn't vary more than 1e-7 between iterations (`-eps 1e-7`). In this case no textual information will be given in the output console (`-verb 0`).

As results, the[[KerDenSOM]] application will generate the following output files:

* `test.cod` The final code vector file in the format described above
* `test.inf` Information file about the parameters used and the resulting Kernel width and quantification error
* `test.his` Information about the number of input vectors assigned to each code vector. It is like an histogram
* `test.err` Average quantization error for each code vector
* `test.LCurveInfo` Information about each deterministic annealing step
* `test_0.cod` to`test_9.cod` One codevector file for each deterministic annealing step in the format described above
* `test_0.his` to`test_9.his` One histogram file for each deterministic annealing step in the format described above
* `test_0.err` to`test_9.err` One average quantization error  file for each deterministic annealing step in the format described above
* `test_0.vs` to`test_9.vs` One code vector assigments file for each deterministic annealing step in the format described above



In this case the test.LCurveInfo contains the following information:


```

File, Regularization, Functional, Sigma
0, 5, 811.804, 8.59759
1, 1.05737, 681.755, 2.02034
2, 0.223607, 554.105, 0.549631
3, 0.0472871, 470.064, 0.168652
4, 0.01, 452.133, 0.0911576


```

__Example 2: Maps a set of data stored in "test.dat" file into a 10x7 hexagonal map using no deterministic annealing steps__


```

$ classify_kerdensom -i test.dat -o test -xdim 10 -ydim 7 -steps 0 -reg0 4.5 -verb 1 -hexa


```

In this case the following parameters are set by default:


```

nput data file : test.dat
Output file name : test
Horizontal dimension (Xdim) = 10
Vertical dimension (Ydim) = 7
Hexagonal topology
Initial smoothness factor (reg0) = 4.5
Gaussian Kernel function
Total number of iterations = 200
Stopping criteria (eps) = 1e-07
verbosity level = 1
Do not normalize input data


```

In this case we are going to generate an 10x7 (`-xdim 10` and`-ydim 7`) output map with a regularization factor of 4.5 (`-reg0 4.5`) . A gaussian kernel function is going to be used for the Kernel-density estimator (`-gaussian`). An hexagonal topology is going to be used (`-hexa`). The algorithm will stop when the sigma value (kernel width) doesn't vary more than 1e-7 between iterations (`-eps 1e-7`). In this case a progress bar and elpased/estimated time will be shown in the output console (`-verb 1`).

In this case, the following files are going to be generated:

* `test.cod` The final code vector file in the format described above
* `test.inf` Information file about the parameters used and the resulting Kernel width and quantification error
* `test.his` Information about the number of input vectors assigned to each code vector. It is like an histogram
* `test.err` Average quantization error for each code vector
* `test.LCurveInfo` Information about each deterministic annealing step. This file will contain information about the only algorithm step. It is useful to know  the value of the cost function and the kernel width.



__Example 3: Use Kernel c-means (no regularization) to cluster a set of data stored in "test.dat" file into a 5 clusters__


```

$ classify_kerdensom -i test.dat -o test -xdim 5 -ydim 1 -steps 0 -reg0 0 -verb 1 -saveclusters


```

In this case the following parameters are set by default:


```

Input data file : test.dat
Output file name : test
Horizontal dimension (Xdim) = 5
Vertical dimension (Ydim) = 1
Initial smoothness factor (reg0) = 0
Gaussian Kernel function
Total number of iterations = 200
Stopping criteria (eps) = 1e-07
verbosity level = 1
Do not normalize input data 


```

In this case we are going to generate 5 cluster centers (`-xdim 5` and`-ydim 1`). A gaussian kernel function is going to be used for the Kernel-density estimator (`-gaussian`). The algorithm will stop when the sigma value (kernel width) doesn't vary more than 1e-7 between iterations (`-eps 1e-7`). Since the`-saveclusters` parameter is used a list of input data assigned to each cluster is stored in the`test.0` to`test.4` files. In this case a progress bar and elpased/estimated time will be shown in the output console (`-verb 1`).

In this case, the following files are going to be generated:

* `test.cod` The final code vector file in the format described above
* `test.inf` Information file about the parameters used and the resulting Kernel width and quantification error
* `test.his` Information about the number of input vectors assigned to each code vector. It is like an histogram
* `test.err` Average quantization error for each code vector
* `test.LCurveInfo` Information about each deterministic annealing step. This file will contain information about the only algorithm step. It is useful to know  the value of the cost function and the kernel width
* `test.0` to`test.4` Each file is a list of the input data vectors assigned to each codevector (cluster)



It is important to note that since no regularization is used the algorithm reverts into a clustering technique named Kernel c-means. The codevectors can be interpreted as cluster centers.

--[[Main.AlfredoSolano]] - 24 Jan 2007
