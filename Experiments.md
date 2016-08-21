**Baseline parameters**

* 32 x 32 grid with 50% in each habitat type
* 20 habitat specialists on each habitat type
* species birth rates uniformly = 2
* global species abundance distribution proportional drawn from lognormal distribution P(x <= 8) = 0.001
* mortality rates = 0.5
* recruitment rates = 1
* dispersal of propagules of all species is Gaussian with P( x <= 16) = 0.99 (d=4.9561)
* dispersal of previously established individuals ('movement') is the same as for propagules, but only for individuals established in their non-preferred habitat
* carrying capacity of each cell = 100 
* immigration rate = 0.01
* 250 time steps, saving all
* 100 runs for each set of parameters

**Default summary parameters**

+ only use last timepoint to calculate statistics
+ calculate mean, variance, median and 2.5th, 97.5th quantiles across spatial units
+ calculate mean, variance, median and 2.5th, 97.5th quantiles across multiple runs as well as report summaries for each run individually
+ spatial unit grain size is indicated by 'level' or 'L'.
  + **1**: 1x1
  + **2**: 2x2
  + **3**: 4x4
  + **4**: 8x8
  + **5**: 16x16
+ s_level<1-5> : 3 occupancy categories using breakpoints 0.33, 0.66, useful for comparing number of core and transient species tallied based on temporal occupancy vs based on biological categories
+ s_occdist_L<1-5> : occupancy categories in intervals of 0.05, useful for plotting temporal occupancy distributions, but NOT for comparing classifications


## Experiment 1 
**Dispersal distance, movement distance and habitat spatial autocorrelation (heterogeneity)**

All possible combinations of choose one type of dispersal, one type of movements, and one level of spatial autocorrelation:

* Types of dispersal or movement
  * For maxD in {1, 2, 4, 8, 16, 32}, there is P(x <= maxD) = 0.99 under Gaussian dispersal
  * Adjacent cell only dispersal with prob of leaving cell = 0, 0.5, 1
  * Uniform dispersal with max distance = 32*sqrt(2)
* Habitat spatial autocorrelation
  * Range of exponential variogram model set to 1, 2, 4, 8, 16

### Naming Conventions

Dispersal or movement kernels: d is for propagule dispersal, v is for adult movement 
 + a0 = adjacent cell dispersal with probability = 0 of moving
 + a0.5 = adjacent cell dispersal with probability = 0.5 of moving
 + a1 = adjacent cell dispersal with probability = 1 of moving
 + g<D> = gaussian dispersal with probability = 0.99 that dispersal distance is <= D
 + u45 = uniform dispersal within a radius of 45 (unlimited dispersal on the 32 x 32 grid)

Habitat spatial autocorrelation: dcorr is used to refer to the range of the variogram model
 + distances are 1, 2, 4, 8, or 16 

### Summaries
+ used last 40 timepoints to calculate temporal occupancy


