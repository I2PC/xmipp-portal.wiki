
 _fft_ of the projection has been calculated we must run the spectra program in order to determine the position of the reflections in the Fourier domain.

Specifically, two important actions are carried out with Spectra:

1. The indexation of the lattice, that is, the generation of the indices that fix the lattice points.
1. The determination of the lattice vectors in the fourier domain.

This information is included in the output file
#### Indexation of the lattice and determination of the lattice vectors



* In the Spectra tool Bar we go to<tt> file-open-file.fft</tt>and then select suitable magnitudes for X+ (<tt> 250</tt>), Y+ (<tt> 250</tt>) and Y- (<tt> 150</tt>).
* Then , In the Spectra tool Bar we go to<tt> Tools-display controls</tt>and select suitable magnitudes for X+ (<tt> 250</tt>), Y+ (<tt> 250</tt>), Y- (<tt> 150</tt>), low (<tt> 0</tt>), high (<tt> 100</tt>), Magnitude (<tt> 2</tt>), spot radius (<tt> 2</tt>) and  scale (<tt> 2</tt>). The resulting image is displayed below



/spectra1.jpeg



* Now, we determine the lattice vectors in the fourier domain. However, before we do this, we will calculate the theorical dimensions of this vectors by using the following Xmipp command<tt>xmipp_lattice_vectors -lattice_a [0,64] -lattice_b [55.42,-32] -crystal_size 1024 -ang 120.00  -60.00  70.0</tt> which yields



<PRE> a  =(0,64) (64) b  =(55.42,-32) (63.9951) ap =(-20.5918,-36.9862) (42.332) bp =(-39.5434,15.0972) (42.3274)  Angle from ap* to bp*=98.2103</PRE>



* The vectors of our interest are the ones highlighted in blue. To select the coordinates of these vectors in the lattice we go to<tt> Tools-image query</tt>. This action displays a window where the coordinates of the mouse in the lattice are shown. A small red circle is drawn in the lattice when a point is selected. The resulting image is shown below



/spectra2.jpeg



* According to the blue vectores shown above, we must choose the right indices for the red circles of the figure. Specifically, the top circle should have the coordinates<tt> (-4, 0)</tt>, whereas the bottom red circle should have the coordinates<tt> (0, -6)</tt>





* Once we have indexed the lattice we go to<tt> Tools-lattice refinement-refine</tt> and see the profile of the lattice as shown below

/spectra3.jpeg
#### Evaluation of the lattice refinement and generation of ouput files



* We can study the accuracy of the lattice refinement that we have just carried out by checking<tt> data information - lattice parameters</tt>. The coordinates of these vectores should match (with a reasonably high precission) the vectors calculated with Xmipp _lattice_vectors (shown above in blue).





* Finally, we generate the ouptut files that contain the information of the indexes of the lattice and the lattice vectors. To do this, we  go to<tt> Tools - MMBOX refinement</tt>. Please note the value of the script parameters Istep (<tt> 25</tt>), Imaxcor (<tt> 25</tt>) and Threshold (<tt> 0.13</tt>).



-- [[Main.JavierRodriguez]] - 12 Mar 2007


