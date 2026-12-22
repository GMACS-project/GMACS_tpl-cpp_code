Note to self: this is a prompt to address the issue that running a 
retrospective analysis using a pin file requires the phases of estimable 
ADMB parameters to be turned "off" when a parameter is turned on in a 
time block that occurs after the retrospective time window. 

# The problem

## normal GMACS model run

A GMACS model run consists of running the gmacs executable using information and
other input files specified in the "gmacs.dat" file from a shell command file that includes 
commandline inputs. For a "normal" run, gmacs.dat will have the option `numPeels` set to zero and 
the shell commandline option "-retro" will be missing or the commandline option will be set to 0. 
The gmacs.dat specifies other model variables such as start and end years, options such as 
the maximum estimation phase, and a data file, a control file, and a projections file. 
The control file defines the parameters the model should estimate (or keep fixed) by 
finding the set of estimated parameters that minimizes an "objective function" that 
characterizes the fit of the model to the data listed in the data file. The objective function 
value is based on the negative log-liklihood of fits to the data, priors on parameters, 
and other penalties. The elements contributing to the objective function value 
and how they are calculated are defined in the "gmacsbase.TPL" file's PROCEDURE_SECTION.
The objective function value is minimized using a gradient search algoirth.  

When the model finishes running successfully, it creates a "gmacs.par" file in the same folder as the shell script 
that lists the model's objective function value and maximum parameter gradient on the first line, 
then parameter labels on one line and values on the next. This file can be used as a "pin" file to 
specify initial parameter values for other model runs with the same parameter structure. 
However, if the parameter structure is changed then the pin file may not be valid any longer 
and would improperly initialize the parameter values for a new model run.

## General context

  * ADMB modeling framework: /Users/williamstockhausen/Work/Programming/admb
  * GMACS project (this project): .
  * GMACS main TPL file: "./gmacsbase.TPL"
  * Build script: use CMake and ./CMakeLists.txt
  * Complete TPL: "./_build/gmacs.tpl"
  * TPL converted to C++: "./_build/gmacs.cpp", "_build/gmacs.tpl"
  * Other C++ code: "./src", "./include"
  * Executable: "gmacs" or "gmacs.exe" in "./_build"


## Retrospective model runs

A retrospective model run is one that specifies `numPeels` > 0, either through the gmacs.dat file or 
the -retro commandline option. If `nyr` is the end fishery year for a normal gmacs run (specified in 
gmacs.dat), this means that the model should ignore data and parameters that correspond 
to years > nyr-numPeels. The "current" version of gmacsbase.TPL 
([v.3.00.04](https://github.com/GMACS-project/GMACS_tpl-cpp_code/blob/b152585941dec033b19df419104c4dee98cbd26b/gmacsbase.TPL)) 
works correctly for a retrospective run without a pin file but does not run correctly with a pin file 
from the "normal" model run because it determines which parameters should be estimated and 
how many values a parameter vector as if it were a normal model run with the end year set to `nyr`-numPeels. 
For a retrospective run to correctly use a pin file based on a normal model run, it needs to calculate 
parameter vector sizes as if for a normal model run but set the estimation phase for parameter vector elements 
that correspond to years after `nyr`-`numPeels` to negative so the values are not estimated.

To the maximum extent possible, do not modify code in the TPL other than what is necessary. Other than the 
parameter vectors identified in 2. below, prefer adding a variable rather than refactoring an existing one.

To do this, 
  1. The lower limit of each time block associated with a parameter vector 
     defined in the PARAMETER_SECTION as an init_number_vector or init_bounded_number_vector needs 
     to be examined to determine if it exceeds `nyr-numPeels`. If it does, the associated value in 
     the estimation phase vector needs to be < 0. The estimation phase vector needs to be determined in 
     the DATA_SECTION of the TPL based on inputs from the control (ctl) file and additional 
     calculations made after reading in the control file. 
       a. Make sure to check the phase vector associated with each of of the parameter vectors identified 
          in 1. and trace it back how it is treated in the DATA_SECTION to verify you are working with the 
          correct combination of parameter vector and estimation phase vector.
  2. Parameter vectors defined as an init_dev_vector or init_bounded_dev_vector in the PARAMETER_SECTION 
     need to be refactored to be defined as an init_number_vector or init_bounded_number_vector (respectively). 
    a. Make sure to check the phase associated with each of of the parameter vectors identified 
       in 2. and trace it back how it is treated in the DATA_SECTION to verify you are working with the 
       correct combination of parameter vector and estimation phase.
    b. Then, the estimation phase for each of the vectors in 2. needs to be converted from an integer to an 
       ivector with the same length as the associated parameter vector and with the same values as the 
       original estimation phase integer.
    c. Then, for each parameter vector in 2., the years that the elements of the vector correspond to 
       need to be determined and the associated estimation phase needs to be set to -1 to turn off estimation. 
       This needs to be done in the DATA_SECTION based on inputs from the control (ctl) file and additional 
       calculations made after reading in the control file.
    d. Then, for each parameter vector in 2., a sum-to zero penalty needs to be added to the penalties 
       vector nlogPenalty that contributes to objective function value `objfun`. `nlogPenalty` should 
       be re-dimensioned to 14, as should the `Penalty_emphasis` vector. `Penalty_emphasis(14)` should be set 
       to 1000. The equation for nlogPenalty(14) should be: `nlogPenalty(14) += square(sum(p));`, 
       where `p` is a parameter vector from 2.

## Retrospective run refactoring context

  * Files and folders for model run using GMACS v3.00.04 (do not edit or change files)
    - Tanner crab 
      - gmacs.dat file:     ./testing/runs_20261216_v3-00-04/TannerCrab_v30004_M/gmacs.30004.M.dat
      - data file:          ./testing/runs_20261216_v3-00-04/TannerCrab_v30004_M/TannerCrab_202609-Data.30001.dat
      - control file:       ./testing/runs_20261216_v3-00-04/TannerCrab_v30004_M/TannerCrab_202609-22_03d5_a.30004.M.ctl
      - projection file:    ./testing/runs_20261216_v3-00-04/TannerCrab_v30004_M/TannerCrab_202609-Data.30001.prj
      - pin file:           ./testing/runs_20261216_v3-00-04/TannerCrab_v30004_M/gmacs.30004.M.par
      - normal run results: ./testing/runs_20261216_v3-00-04/TannerCrab_v30004_M/run
  * Files and folders for model runs while developing v3.00.05:
    - Tanner crab 
      - gmacs.dat file:  ./testing/runs_20261217_v3-00-05/TannerCrab_v30005_Retro/gmacs.30004.M.dat
      - data file:       ./testing/runs_20261217_v3-00-05/TannerCrab_v30005_Retro/TannerCrab_202609-Data.30001.dat
      - control file:    ./testing/runs_20261217_v3-00-05/TannerCrab_v30005_Retro/TannerCrab_202609-22_03d5_a.30004.M.ctl
      - projection file: ./testing/runs_20261217_v3-00-05/TannerCrab_v30005_Retro/TannerCrab_202609-Data.30001.prj
      - pin file:        ./testing/runs_20261217_v3-00-05/TannerCrab_v30005_Retro/gmacs.30004.M.par
      - normal run:      ./testing/runs_20261217_v3-00-05/TannerCrab_v30005_Retro/run_retro_0
      - retro run:       ./testing/runs_20261217_v3-00-05/TannerCrab_v30005_Retro/run_retro_4

## Refactoring approach

I will provide you with a highlighted section I from which I want you to derive an ivector to use as the vector defining the 
estimation phases for a parameter vector. I will then ask you to suggest edits to the section to create this vector.