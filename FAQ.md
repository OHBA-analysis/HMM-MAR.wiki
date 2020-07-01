

Slowly growing FAQ – will keep adding question as they come up.

- [How do I get started?](#Q1)

- [Can I get in contact and ask questions?](#Q2)

- [How do I choose the type of model?](#Q3)

- [If the code is able to use different state distributions, then why is it called HMM-MAR?](#Q4)

- [Why every time I run it I don’t get exactly the same solution?](#Q5)

- [It takes too long to run, what can I do?](#Q6)

- [And if it uses too much memory?](#Q7)

- [How many states should I choose?](#Q8)

- [Which parcellation should I use in MEG? How many parcels? Should I use subcortical ones?](#Q811)

- [How can I interrogate the properties of the states?](#Q81)

- [Do you really think the brain has a discrete number of states?](#Q9)

- [I am getting precision problems, what can I do?](#Q10)

- [One state is dominating the entire data set.](#Q11)

- [Single states explain entire subjects or sessions, so that there is little or none state switching.](#Q12)

- [I am getting errors on the parfor loops (parallel computing), what is going on?](#Q13)

- [In fMRI, how can I focus my decomposition on functional connectivity?](#Q14)

- [Can I control the switching rate of the states?](#Q15)

- [The length of the state time courses does not coincide with the data, what can I do?](#Q16)


## <a name="Q1"></a> How do I get started? 

We have applied the HMM to various types of data, including M/EEG and fMRI. For M/EEG, a good point to start is [Quinn et al. (2018)]( https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6121015/), and the associated [tutorial](https://github.com/OHBA-analysis/Quinn2018_TaskHMM). More examples can be found in the [Examples](https://github.com/OHBA-analysis/HMM-MAR/wiki/Examples) section of this Wiki, and [here](https://github.com/OHBA-analysis/HMM-MAR/tree/master/examples) – which can be easily tailored to other data sets and settings. For fMRI, [this one](https://github.com/OHBA-analysis/HMM-MAR/blob/master/examples/PNAS2017_fullpipeline.m) can be used as a starting point. 

## <a name="Q2"></a> Can I get in contact and ask questions? 

Yes, please. But maybe after having a look to this FAQ and the rest of the Wiki. 

## <a name="Q3"></a> How do I choose the type of model?

That depends on the type of data and what aspects of the data one wants to focus on. If analysing MEG or EEG data with many sensors or sources, then the [Time-Delay Embedded HMM](https://www.nature.com/articles/s41467-018-05316-z) is a sensible choice (_options.embeddedlags_) If using intracranial data or just a few sensors or channels, and especially if you care about directionality, then the [HMM-MAR](https://www.sciencedirect.com/science/article/pii/S1053811915010691) is adequate; note that this is a more complex model, so, if that causes problems, the Time-Delay Embedded HMM is a safe bet. When analysing fMRI data, we have always used an [HMM with Gaussian-distributed states](https://www.pnas.org/content/114/48/12827.short). If one just cares about connectivity, then the mean of the Gaussian distribution can be fixed to zero (_options.zeromean=1_). If the registration is not very good, then maybe the covariance matrix can be set to be equal for all states (_options.covtype=’uniquefull’_); see also [Q12](#Q12).  

## <a name="Q4"></a> If the code is able to use different state distributions, then why is it called HMM-MAR? 

The MAR (Multivariate AutoRegressive model) was the model used in our first publication with this toolbox, so in part this is for historic reasons. Also, the rest of the distributions can be considered a generalisation of the MAR. 

## <a name="Q5"></a> Why, every time I run it, I don’t get exactly the same solution? 

Same than with ICA and many other computational methods, the inference process that is used to estimate the parameters of the model can be a bit complex. The optimisation problem that this process is trying to solve often has different local minima, and, since there is some randomness in the initial conditions of the inference, this can converge differently in each run. This depends on the data and the specification of the model, but, in our experience, the optimisation problem often has one single solution, sometimes two, and only occasionally more than that. In any case, these solutions are always valid, the information is there, but is represented slightly differently. For this reason, we would recommend run the model various times and inspect every solution separately.  

We can also use this stochasticity to our advantage. For example, if we want to find differences in certain feature (e.g. fractional occupancy) between two groups, we could combine the different runs into a single test to boost statistical power; see [Vidaurre et al., 2019](https://onlinelibrary.wiley.com/doi/full/10.1002/hbm.24442) for details about how to to that in practice, and [this](https://github.com/vidaurre/HBM2018) Github repository 

## <a name="Q6"></a> It takes too long to run, what can I do? 

Using stochastic inference will make things much faster; see [Vidaurre et al. 2018](https://www.sciencedirect.com/science/article/pii/S1053811917305487) and check the corresponding [section of the User Guide](https://github.com/OHBA-analysis/HMM-MAR/wiki/User-Guide#stochastic).

## <a name="Q7"></a> And if it uses too much memory?

Same answer. 

## <a name="Q8"></a> How many states should I choose?

There is not really an exact answer to this one. More states will give a more fine-grained solution; fewer states will be coarser. It depends on the question and data, but, in general, running the model in half-splits of the data and comparing the robustness of the estimations is a good way to decide an upper bound in the number of states. 

## <a name="Q811"></a>Which parcellation should I use in MEG? How many parcels? Should I use subcortical ones?

When looking at whole brain, it is normal to use a 30-60 regions parcellation. This recommendation is not specific to the HMM, but more due to the fact that we normally use leakage correction (correction for volume conduction), which removes a lot of variance from the signal. A higher number will result in removing too much signal for an HMM analysis (or any other analysis) to be useful. Of course, one should always use a parcellation that suits the scientific question at hand. 

About the subcortical areas, the signal-to-noise ratio for those is obviously lower, so it would make sense to check the SNR first. If that is too low, then adding the subcortical areas would just make the HMM estimation noisier – but still primarily driven by the regions with a higher SNR (e.g. motor)  

## <a name="Q81"></a> How can I interrogate the properties of the states?

Depending on the type of model used, there are various functions that can be readily invoked. If the model is a Gaussian distribution endowed with a mean parameter (the model was trained with _options.zeromean=0_), then the function _getMean_ will extract the mean activation for any given state.  

If the model is a Gaussian distribution endowed a state-specific covariance matrix (the model was trained with _options.covtype=full_, or  _options.covtype=diag_), then the function _getFuncConn_ will do the job. 

If the model is a MAR model (i.e. _options.order_ was higher than 0), then the function _getMARmodel_ can be used. 

If the model is a time-delay embedded HMM (TDE-HMM; the model was trained specifying _options.embeddedlags_), then _getAutoCovMat_ will provide the autocovariance (or cross-correlation, depending on terminology) matrix of the state in question.  

## <a name="Q9"></a> Do you really think the brain has a discrete number of states? 

I don’t know. This is just an analysis technique, giving you a certain perspective of the data. Whether the HMM is useful or not, depends on the aspect in the data that we aim to interrogate. 

## <a name="Q10"></a> I am getting precision problems, what can I do? 

Sometimes warnings saying things like “Matrix is close to singular or badly scaled”, or an error informing of “Issues of precision”, can occur. There are two reasons because this might happen. 

First, it is possible that your data has some huge artefact, like for example a large peak. If that is the case, then the _likelihood_ for the states to explain this part of the data is so small that falls under the threshold of what Matlab can represent. When this happens, one normally sees the “singular matrix” warning. The only solution in this case is to clean these artefacts. 

Second, it is possible that you are using a too complex model (e.g. a MAR model with too large order), which explains the data so well that the error falls under the precision threshold. This happens also when we are using a MAR model on too many channels. The solution is either to reduce the order of the MAR, or to use PCA (_options.pca_) on the channels, or to use the [Time-Delay Embedded HMM](https://www.nature.com/articles/s41467-018-05316-z).

## <a name="Q11"></a> One state is dominating the entire data set.

The chosen model is too complex, and one single state explain a very large amount of variance so that the others become unnecessary. Most likely you are using the MAR model. Again: reduce the order of the MAR, or to use PCA (_options.pca_) on the channels, or to use the [Time-Delay Embedded HMM](https://www.nature.com/articles/s41467-018-05316-z).

## <a name="Q12"></a> Single states explain entire subjects or sessions, so that there is little or none state switching.

This typically happens because the registration of the subjects is not very good, or/and the amount of data per subject is not large enough. Specially, when using full covariance matrices (_covtype=’full’_), it might be that the (regions by regions) average functional connectivity matrices are so dissimilar between subjects that the best solution the HMM can come up with is to assign one state to each subject; that is, between-subject differences massively dominate within-subject changes. The function _corrStaticFC_ can help to diagnose if this is the case (see User Guide).

In fMRI, the best solution is to improve the registration, or, if not possible, to use _covtype=’uniquefull’_, which will make all the states to have the same connectivity; see [User Guide](https://github.com/OHBA-analysis/HMM-MAR/wiki/User-Guide#estimation). Another option to keep the functional connectivity information is to use PCA (_options.pca_), which we have found to help sometimes. We are actually working to provide a better solution for this problem, but that's still work in progress.  

When using models that contain spectral information (MAR or Time-Delay Embedded) this might also happen when the frequency profiles of the subjects are too distinct – but this is rare. Another possibility, when working with source-reconstructed M/EEG data, is that the sign ambiguity issue is causing the problem (see the "Sign flipping" section in the User Guide). 

## <a name="Q13"></a> I am getting errors on the parfor loops (parallel computing), what is going on?

Matlab's parallel computing can be a temperamental creature, and also the error messages are not great to diagnose what happens. We have found errors for certain combinations of Matlab distributions and operating systems, which do not seem to be related to the HMM code. If the problem persists, disabling the parallel computing feature by setting _options.useParallel=0_ should solve the issue. 

## <a name="Q14"></a> In fMRI, how can I focus my decomposition on functional connectivity?

Changes in the variance of the signal are always going to affect the estimation, but the best we can do (for now) is to use _options.zeromean=1_ and _options.covtype=’full’_.

## <a name="Q15"></a> Can I control the switching rate of the states?

Yes, with _options.DirichletDiag_, which tweaks the prior probability of remaining on the same state. Unfortunately, this depends on how much data we have (how many time points), so it is difficult to provide a solid recipe. You might want to increase one order of magnitude at a time, starting from _options.DirichletDiag=10_.

## <a name="Q16"></a> The length of the state time courses does not coincide with the data, what can I do?
This happens when using the MAR model or the Time-Delay Embedded HMM. The function [padGamma](https://github.com/OHBA-analysis/HMM-MAR/blob/master/utils/general/padGamma.m) can fill the state time courses to have the same length of the data, for convenience. 




