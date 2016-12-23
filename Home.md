## Welcome to the sgd wiki!
### The goal of this project is to provide a smart implementation of gradient descent with pure java,reserving the flexibility
of the algorithm.
Here is an example:

        ImmutableList<LabeledPoint> samples = generateSamples(1000);

        GradientDescent gradientDescent = GradientDescent
                .newGradientDescent()
                .learningRate(0.1)
                .iterations(1000)
                .batchSize(100)
                .epsilon(0.01)
                .learningRateUpdater(LearningRateUpdater.CONST)
                .noiseUpdater(NoiseUpdater.ELASTIC_NET, 0.8)
                .sampler(Sampler.RANDOM)
                .hypothesis(Hypothesis.LOGISTIC)
                .build(samples);

        ResultModel model = gradientDescent.run();

        System.out.println(model);

Simple? Of course.Moreover,the [jblas](http://jblas.org/) package provides the support of vectorization,it turns out to be fast enough.