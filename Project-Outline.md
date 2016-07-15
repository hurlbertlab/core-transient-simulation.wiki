# Goals

* Quantify misclassification of core/transient status.
* Evaluate relationship between occupancy and abundance.
* Evaluate scale-dependence of core/transient proportion.
* Evaluate effects of habitat heterogeneity on core/transient proportion.
* Evaluate effects of community size and other parameters?

# Features

* Simulated on a grid with two habitat types.
  * Grids generated randomly according to aggregation parameter.
* Species assigned to be specialist or generalist (prefer one or both habitat types) and to be common or rare.
  * Species preferring one type with have lower net reproductive rates in the less preferred habitat.
  * Common species have higher net reproductive rates than rare species.
* Community dynamics occur through birth-dispersal-establishment-death.
  * Communities have fixed carrying capacity.
  * Order of processes: birth/emmigration - dispersal - establishment - death (Does order affect outcome?)
    * Pool of available propagules determined by births and long-distance emmigration from global pool.
    * Propagules move random direction & distance according to dispersal kernal.
    * Established individuals move in a random direction and distance according to a separate movement kernel.
    * Propagules and individuals arriving in each cell establish probabilistically according to niche and spaces available.
    * Deaths occur probabilistically.
* Initial metacommunity generated randomly, allowed to reach 'equilibrium'
  * Need a way to monitor simulation and verify that equilibrium reached 
* Monitor population dynamics in set of cells
  * Classify species in each cell as core/transient
  * Calculate mean abundance within each cell and globally across the metacommunity.
* Report summary statistics
  * Report under perfect, imperfect, and biased sampling
  * Species richness in different occupancy categories
  * Rates of mis-categorization as core/transient.
  * Abundance in different occupancy categories.
  


# Additional features?
* Non-constant death rates?
* Species have same dispersal from both habitat types?