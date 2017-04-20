A simple example usage:

    import JmooExperiment
    from Algorithms.NSGAII import NSGAII
    from Problems.Fonseca import Fonseca
    from Problems.Constrex import Constrex
    from Stats.Common import Evaluations, Mean, Median, Population
    from Stats.MeasuresOfSpread import Diversity
    from Criteria.Common import MaxGenerationsCriteria
    
    J = JmooExperiment.JmooExperiment()
    J.set_algorithms(NSGAII)
    J.set_problems(Fonseca(num_variables=2))
    J.set_stats_to_track(Population, Median, Mean, Evaluations, Diversity)
    J.set_settings({"Population Size": 100, "Stopping Criteria": MaxGenerationsCriteria(10),"Print Stats": True})
    
    run_stats = J.run()