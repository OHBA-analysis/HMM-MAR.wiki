HMM-MAR produces a probabilistic segmentation of (possibly multichannel) data into states (or brain networks) that are driven and characterised by their time and spectral signatures. The inference procedure simultaneously estimates when the states happen and what are the parameters describing their probability distribution. This section aims to provide a short theoretical introduction about what this means, how is done and what it can be done with the products of this segmentation. For a more detailed description, please refer to the published [paper](http://www.sciencedirect.com/science/article/pii/S1053811915010691).

### Model description

The HMM-MAR has two key ingredients: the Hidden Markov Model (HMM) and the Multivariate Autoregressive model (MAR). An HMM describes a time series as a sequence of states, where each state has its own model of the observed data (i.e., the observation model) and the probability of being at a given state at each time point depends on the states assignment in the previous time point. The transition probabilities (how likely is to be in state _j_ if we were in state _i_ just before) are also estimated by the model. 

Our observation model corresponds to a MAR model, which characterises the behaviour of time series by linear historical interactions between the observed time series from different brain regions. In different words, a MAR model aims to predict the multichannel signal value at each time point as a linear combination of signal values at previous time points.  MARs are able to characterise the frequency structure of the data, and by making the model multivariate, are able to capture interactions (e.g., coherence) between multiple brain regions. Therefore, each state is related to a different set of multi-region autoregression coefficients describing the neural oscillations.  

We provide a full Bayesian formulation of the model, where every element of the model is described in terms of its probability distribution. Unfortunately, there is not a closed-form, analytical solution for the values of these parameters given the data; on these grounds, we use variational Bayes inference, described elsewhere. The output of the inference is then the HMM-MAR model, including the states' description and the transition probabilities, and the state time courses, that is, when each state is active. A supplementary output is the Viterbi path, defined as the most likely sequence of states. This is conceptually different to the state time course, which instead relates to the sequence of states that are individually the most probable. Also, the Viterbi path is a not-probabilistic assignment: unlike the state time courses, that are probabilities, for the Viterbi path we have at each time point a categorical assignment to one and only one state.

### MAR parametrisation

MAR models have an order parameter _P_, which defines how far we go back in time to predict each time point. The most typical MAR model uses a complete parametrisation, where the prediction of each time point _t_ uses lags (_t-1_,_t-2_,...,_t-P_).

### Spectral description of the states

Because of the MAR correspondence with the frequency domain, the state segmentation is driven by the spectral content of each separate channel and the spectral relations between channels. Once the HMM-MAR model is trained and we have the state time courses, we can estimate the spectral content of the model following one of these two methods:

1. A parametric estimation, using the MAR coefficients.
2. A nonparametric estimation, using a novel statewise version of the multitaper introduced [here](http://www.sciencedirect.com/science/article/pii/S1053811915010691).

In the parametric case, we can use the MAR coefficients as returned by the model. These coefficients correspond to a maximum a posteriori estimation (which means that they has been regularised by the prior), and, as described above, can have an incomplete parametrisation. For the sake of spectral estimation, we prefer to re-estimate the MAR coefficients using maximum likelihood, as is standard in the signal processing literature, and use a complete parametrisation (using lags 1,2,...,order). This is the default behaviour of the toolbox. 

In the non-parametric case