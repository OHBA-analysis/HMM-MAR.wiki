

Slowly growing FAQ – will keep adding question as they come up.

- [How do I get started?](#Q1)

- [Can I get in contact and ask questions?](#Q2)

- [How do I choose the type of model?](#Q3)

- [If the code is able to use different state distributions, then why is it called HMM-MAR?](#Q4)

- [Why every time I run it I don’t get exactly the same solution?](#Q5)

- [It takes too long to run, what can I do?](#Q6)
- [](#Q7)
- [](#Q8)
- [](#Q9)
- [](#Q10)



## <a name="Q1"></a> How do I get started? 

We have applied the HMM to various types of data, including M/EEG and fMRI. For M/EEG, a good point to start is [Quinn et al. (2018)]( https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6121015/), and the associated [tutorial](https://github.com/OHBA-analysis/Quinn2018_TaskHMM). More examples can be found in the [Examples](https://github.com/OHBA-analysis/HMM-MAR/wiki/Examples) section of this Wiki, and [here](https://github.com/OHBA-analysis/HMM-MAR/tree/master/examples) – which can be easily tailored to other data sets and settings. For fMRI, [this one](https://github.com/OHBA-analysis/HMM-MAR/blob/master/examples/PNAS2017_fullpipeline.m) can be used as a starting point. 

## <a name="Q2"></a> Can I get in contact and ask questions? 

Yes, please. But maybe after having a look to this FAQ and the rest of the Wiki. 

## <a name="Q3"></a> How do I choose the type of model?

That depends on the type of data and what aspects of the data one wants to focus on. If analysing MEG or EEG data with many sensors or sources, then the [TDE-HMM](https://www.nature.com/articles/s41467-018-05316-z) is a sensible choice. If using intracranial data or just a few sensors or channels, and especially if you care about directionality, then the [HMM-MAR](https://www.sciencedirect.com/science/article/pii/S1053811915010691) is adequate; note that this is a more complex model, so, if that causes problems, the TDE-HMM is a safe bet. When analysing fMRI data, we have always used an [HMM with Gaussian-distributed states](https://www.pnas.org/content/114/48/12827.short). If one just cares about connectivity, then the mean of the Gaussian distribution can be fixed to zero (**_options.zeromean=1_**); if the registration is not very good, then maybe the covariance matrix can be set to be equal for all states (**_options.covtype=’uniquefull’_**).

## <a name="Q4"></a> If the code is able to use different state distributions, then why is it called HMM-MAR? 

The MAR (Multivariate AutoRegressive model) was the model used in our first publication with this toolbox, so in part this is for historic reasons. Also, the rest of the distributions can be considered a generalisation of the MAR. 

## <a name="Q5"></a> Why every time I run it I don’t get exactly the same solution? 

Same than with ICA and many other computational methods, the inference process that is used to estimate the parameters of the model can be a bit complex. The optimisation problem that this process is trying to solve often has different local minima, and, since there is some randomness in the initial conditions of the inference, this can converge differently in each run. This depends on the data and the specification of the model, but, in our experience, the optimisation problem often has one single solution, sometimes two, and only occasionally more than that. In any case, these solutions are always valid, the information is there, but is represented slightly differently. 

For this reason, we would recommend run the model various times and inspect every solution separately. 

## <a name="Q6"></a> It takes too long to run, what can I do? 

Using stochastic inference will make things much faster; see [Vidaurre et al. 2018] (https://www.sciencedirect.com/science/article/pii/S1053811917305487) and check the corresponding [section of the User Guide](https://github.com/OHBA-analysis/HMM-MAR/wiki/User-Guide#stochastic)



