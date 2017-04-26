## Learning via a First Example

The following is a minimal example, which uses the NSGAII algorithm to solve the Constrex problem with a population size of 100.  The algorithm will run for exactly 10 generations.  The number of repeats being set to 5 will have NSGAII run on Constrex five times, for statistical validity.

    from jmoo.JmooExperiment import JmooExperiment
    from jmoo.Algorithms.NSGAII import NSGAII
    from jmoo.Problems.Constrex import Constrex
    from jmoo.Stats.Common import Evaluations, Mean, Median, Population
    from jmoo.Criteria.Common import MaxGenerationsCriteria
    from jmoo.ReturnPolicy.Common import ReturnEveryGeneration

    J = JmooExperiment()
    J.set_algorithms(NSGAII)
    J.set_problems(Constrex)
    J.set_stats_to_track(Population, Median, Mean, Evaluations)
    J.set_settings({"Population Size": 100, 
                "Stopping Criteria": MaxGenerationsCriteria(10),
                "Print Stats": True, 
                "Random Seed": 1, 
                "Number of Repeats": 5,
                "Return Policy": ReturnEveryGeneration()})

    experiment_results = J.run()

The output will emit to console and the median & mean of each generation will be tracked by the StatTracker, as well as the number of function evaluations.  These are useful stats to monitor, and not only are there more pre-defined that can be used, but you can create your own as well.




## Understanding Output
When an algorithm runs to completion, it returns data from its StatTracker.  This data is determined based on the Return Policy.  The data is then wrapped into a dictionary element, keyed by the name of the algorithm and problem, and then appended to a list with length based on the number of repeats.

Example result returned by a JMOO Experiment:
{
   "NSGAII": {
          "Constrex": [
                          *algorithm return result* for repeat 1,
                          *algorithm return result* for  repeat 2,
                          ... etc
                      ],
          "Schaffer": [
                          *algorithm return result* for repeat 1,
                          *algorithm return result* for repeat 2,
                          ... etc
                      ],
      },
}


           




## Using Return Policies

Return policies are used to determine exactly what is returned after an algorithm runs.  The return policy then interfaces the StatTracker and requests for the desired result.  Refer to the "*algorithm return result*" in the "Understanding Output" section.

