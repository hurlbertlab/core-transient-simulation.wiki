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

## Experiment 1 
**Dispersal distance, movement distance and habitat spatial autocorrelation (heterogeneity)**

All possible combinations of choose one type of dispersal, one type of movements, and one level of spatial autocorrelation:

* Types of dispersal or movement
  * For maxD in {1, 2, 4, 8, 16, 32}, there is P(x <= maxD) = 0.99 under Gaussian dispersal
  * Adjacent cell only dispersal with prob of leaving cell = 0, 0.5, 1
  * Uniform dispersal with max distance = 32*sqrt(2)
* Habitat spatial autocorrelation
  * Range of exponential variogram model set to 1, 2, 4, 8, 16

