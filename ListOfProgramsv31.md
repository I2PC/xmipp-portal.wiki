

## List of all Xmipp programs v3.1


### By Topic
#### Global parameters



*  [[Common_options]] Options that are common to all Xmipp's programs
*  [[FileFormats]] Description of most commonly used files by Xmipp's programs


---#### Interface



*  [[Apropos_v31]] Search the programs help and descriptions
*  [[Browser_v31]] Browse files in a directory
*  [[Mpi_run_v31]] Run commands in a parallel environment
*  [[Projections_explorerj_v31]] Visualize the projections as an angular distribution
*  [[Protocols_v31]] Create an Xmipp project
*  [[Showj_v31]] Display images, volumes, stacks, metadatas...etc, using [ImageJ](http://rsbweb.nih.gov/ij/) as graphical platform


#### Classification



*  [[Classify_analyze_cluster_v31]] Sort the images in a cluster according to their z-score in a PCA projection
*  [[Classsify_CLTomo_v31]] Align and classify 3D volumes with missing data regions in Fourier space [[#MPI]]
*  [[Classify_compare_classes_v31]] Compare two sets of classes
*  [[Classify_evaluate_classes_v31]] Evaluate the quality of a class
*  [[Classify_kerdensom_v31]] Self-Organizing Map of a set of vectors
*  [[Classify_mpi_cl2d_v31]] Clustering 2D of a set of images [[#MPI]]
*  [[Classify_mpi_cl2d_core_analysis_v31]] Compute the core of a CL2D clustering [[#MPI]]
*  [[Matrix_dimred_v31]] Reduce the dimensionality of data organized in a matrix
*  [[Ml_align2d_v31]] Perform 2D-alignment using a maximum-likelihood target function [[#MPI]]
*  [[Ml_refine3d_v31]] Perform 3D-alignment using a maximum-likelihood target function [[#MPI]]
*  [[Mlf_align2d_v31]] Perform 2D-alignment using a maximum-likelihood target function in Fourier space [[#MPI]]
*  [[Mlf_refine3d_v31]] Perform 3D-alignment using a maximum-likelihood target function in Fourier space [[#MPI]]
*  [[Ml_tomo_v31]] Align and classify 3D volumes with missing data regions in Fourier space [[#MPI]]
*  [[Transform_dimred_v31]] Reduce the dimensionality of a set of images


#### CTF



*  [[Ctf_correct_idr_v31]] Correct CTF using Iterative Data Refinement [[#MPI]]
*  [[Ctf_correct_wiener3d_v31]] Correct the CTF at the volume level using Wiener filtering
*  [[Ctf_create_ctfdat_v31]] Create CTFdat files from a selfile that contains image selfiles for each micrograph
*  [[Ctf_enhance_psd_v31]] Enhance power spectral density Thon rings
*  [[Ctf_estimate_from_micrograph_v31]] Estimate CTF and PSD from a micrograph
*  [[Ctf_estimate_from_psd_v31]] Estimate CTF from a PSD
*  [[Ctf_group_v31]] Generate CTF (or defocus) groups from a single CTFdat file
*  [[Ctf_phase_flip_v31]] Correct for the phase flip introduced by the CTF
*  [[Ctf_show_v31]] Sort PSDs and CTF estimates according to various criteria
*  [[Ctf_sort_psds_v31]] Sort PSDs and CTF estimates according to various criteria


#### Images



*  [[Image_align_v31]] Align a set of 2D images
*  [[Image_align_tilt_pairs_v31]] Align a set of tilted and untilted images
*  [[Image_convert_v31]] Image format converter
*  [[Image_find_center_v31]] Find the center of symmetry of an image or set of images
*  [[Image_header_v31]] Import/export and print image file headers
*  [[Image_histogram_v31]] Calculate histogram from a list of images/volumes
*  [[Image_operate_v31]] A simple images calculator, binary and unary operations [[#MPI]]
*  [[Image_residuals_v31]] Analyze the residuals of an image compared to a volume
*  [[Image_rotational_pca_v31]] Make a rotational invariant representation of the image collection [[#MPI]]
*  [[Image_rotational_spectra_v31]] Computes the rotational spectrum of a set of images
*  [[Image_separate_objects_v31]] Separate a binary image/volume into its connected components
*  [[Image_sort_v31]] Sort a list of images so that one image is similar to its neighbours [[#MPI]]
*  [[Image_sort_by_statistics_v31]] Sort a list of images according to their statistics
*  [[Image_statistics_v31]] Min, max, average and standard deviation of images/volumes
*  [[Image_vectorize_v31]] Produce a vector from pixel values or an image from a vector
*  [[Micrograph_automatic_picking_v31]] Pick particles from a micrograph automatically
*  [[Micrograph_particle_picking_v31]] Pick particles from a micrograph
*  [[Micrograph_scissor_v31]] Extract particles from a micrograph
*  [[Micrograph_tiltpair_picking_v31]] Pick particles from a micrograph


#### Metadatas



*  [[Metadata_convert_to_spider_v31]] Extract selfiles, angles, counts in a Spider docfile
*  [[Metadata_histogram_v31]] Calculate 1D or 2D histograms from metadata columns
*  [[Metadata_import_v31]] Import text files into metadatas
*  [[Metadata_plot_v31]] Plot some values from metadata
*  [[Metadata_selfile_create_v31]] Create metadatas from patterns
*  [[Metadata_split_v31]] Split a metadata in several parts
*  [[Metadata_utilities_v31]] Operate with metadata
*  [[Metadata_xml_v31]] Convert a metadata into a XML file
*  [[Import_box_v31]] Import box files from Eman
*  [[Import_ctfdat_v31]] Import ctfdat files from Xmipp 2.4
*  [[Import_ctfparam_v31]] Import ctfparam files from Xmipp 2.4
*  [[Import_emx_v31]] Import from EMX to metadata
*  [[Export_emx_v31]] Export metadata to EMX


#### Phantoms and PDBs



*  [[Pdb_analysis_v311]] Analyze different features of a PDB
*  [[Pdb_nma_deform_v31]] Deform a PDB along the NMA modes
*  [[Phantom_create_v31]] Create a voxel phantom from mathematical features
*  [[Phantom_project_v31]] Project a voxel volume, PDB or geometrical description
*  [[Phantom_simulate_microscope_v31]] Simulate the effect of the microscope on ideal projections
*  [[Phantom_transform_v31]] Shift, scale or rotate a pdb or geometrical description


#### Angular assignment



*  [[Angular_class_average_v31]] Make class average images and corresponding selfiles from angular_projection_matching docfiles [[#MPI]]
*  [[Angular_continuous_assign_v31]] Locally refine an angular assignment using B-splines [[#MPI]]
*  [[Angular_discrete_assign_v31]] Angular assignment using wavelets
*  [[Angular_distance_v31]] Angular distance between two angular assignments
*  [[Angular_distribution_show_v31]] Show an angular distribution in postscript, chimera or as a histogram
*  [[Angular_neighbourhood_v31]] Which is the angular neighbourhood of a given image?
*  [[Angular_project_library_v31]] Create gallery of projections, specially thought for projection matching [[#MPI]]
*  [[Angular_projection_matching_v31]] Angular assignment in real space [[#MPI]]
*  [[Angular_rotate_v31]] Calculate the new Euler angles after applying a rotation
*  [[Image_commonlines_v31]] Compute common lines among a set of images (it does not make angular assignment)
*  [[Nma_alignment_v31]] Compute deformation parameters according to a set of NMA modes [[#MPI]]


#### Tomography



*  [[Mrc_create_metadata_v31]] Produce a selfile valid for tomography
*  [[Tomo_align_tilt_series_v31]] Align a single tilt series
*  [[Tomo_detect_missing_wedge_v31]] Detect the orientation of the missing wedge
*  [[Tomo_extract_subvolume_v31]] Extract subvolume from a volume
*  [[Tomo_project_v31]] Project a voxel volume as if it were a single axis tomographic series
*  [[Tomo_remove_fluctuations_v31]] Remove illumination fluctuations, specially important in X-ray
*  [[Xray_import_v31]] Import a tilt series from the X-ray microscope
*  [[Xray_project_v31]] Project a voxel volume simulating a X-ray microscope [[#MPI]]
*  [[Xray_psf_create_v31]] Precompute the PSF for X-ray tomography


#### Transformations



*  [[Image_resize_v31]] Resize images or volumes [[#MPI]]
*  [[Transform_add_noise_v31]] Add random noise to the input images
*  [[Transform_adjust_volume_grey_levels_v31]] Linear transformation of the grey values of a volume
*  [[Transform_center_image_v31]] Center a set of images (preferably with a good SNR, e.g., class averages)
*  [[Transform_downsample_v31]] Downsample a micrograph (not for volumes)
*  [[Transform_filter_v31]] Apply different type of filters to images or volumes.
*  [[Transform_geometry_v31]] Apply geometrical transformations to a set of images or volumes
*  [[Transform_mask_v31]] Apply a mask, create a mask, create a blank image and voxel counting [[#MPI]]
*  [[Transform_mirror_v31]] Apply flip around one of the main axis
*  [[Transform_morphology_v31]] Apply morphological filters to images or volumes
*  [[Transform_normalize_v31]] Normalize a set of images or volumes
*  [[Transform_randomize_phases_v31]] Randomize phases of a volume
*  [[Transform_range_adjust_v31]] Adjust the grey level values range
*  [[Transform_symmetrize_v31]] Symmetrize volumes or images
*  [[Transform_threshold_v31]] Threshold images/volumes or generate masks based on thresholds [[#MPI]]
*  [[Transform_window_v31]] Cuts or enlarges an image


#### Volumes



*  [[Chimera_client_v31]] Visualize volumes using Chimera (Projection explorer)
*  [[Reconstruct_art_v31]] Generate 3D reconstructions from projections using ART [[#MPI]]
*  [[Reconstruct_art_pseudo_v31]] Generate 3D reconstructions from projections using ART on pseudoatoms
*  [[Reconstruct_fourier_v31]] Generate 3D reconstructions using Fourier interpolation (arbitrary geometry) [[#MPI]]
*  [[Reconstruct_significant_v31]] Generate 3D reconstructions using Significant weights [[#MPI]]
*  [[Reconstruct_wbp_v31]] Generate 3D reconstructions using Weighted Back Projection [[#MPI]]
*  [[Resolution_fsc_v31]] Estimate high-resolution limit using FRC or DPR between 2 volumes
*  [[Resolution_ssnr_v31]] Estimate the 3D and volumetric Spectral Signal-to-Noise Ratio
*  [[Volume_align_v31]] Align two volumes
*  [[Volume_center_v31]] Set the center of mass of a volume in the volume center
*  [[Volume_correct_bfactor_v31]] Enhance volume correcting by a B-factor
*  [[Volume_enhance_contrast_v31]] Enhance volume contrast
*  [[Volume_find_symmetry_v31]] Locates the orientation of a symmetry axis
*  [[Volume_from_pdb_v31]] Convert a pdb file into a volume
*  [[Volume_initial_simulated_annealing_v31]] Reconstruct using Simulated Annealing
*  [[Volume_reslice_v31]] Reslice a volume from any face
*  [[Volume_segment_v31]] Build a binary mask for a single particle volume
*  [[Volume_structure_factor_v31]] Calculate structure factor of a volume
*  [[Volume_to_pseudoatoms_v31]] Construct a pseudoatomic representation of a volume
*  [[Volume_to_web_v31]] Produce slices and orthogonal projections of a volume as jpeg


#### Tools



*  [[Compile_v31]] Compile a C++ program using Xmipp libraries
*  [[Sqlite3_v31]] Open a SQlite database


#### MPI

Several programs that are memory and cpu intensive have a parallel version based on MPI. Usually =mpi_= is prefixed to the serial program's name. For example, if you want to run an MPI program in 10 nodes:

`mpirun -np 10 xmipp_mpi_program &lt;program_options&gt;`

Some MPI programs have an extra param`--mpi_job_size` that controls how the work is distributed between the different CPUs. Set it to a small number for large images and to a relatively high number for small images.

You can use the`--help` option for more details on each specific MPI program.
