### HMM-MAR model estimation

The estimation of the HMM-MAR model is done through the function _hmmmar()_

`[hmm, Gamma, Xi, vpath, GammaInit, residuals, fehist] = hmmmar (X,T,options)`

Input arguments

* X: a (no. of time points X no. of channels) matrix containing the time series 
* T: a vector containing the length of each trial/segment/subject (the sum of T must be equal to the number of rows of X
* options: a structure with the HMM-MAR training options (see below for further specification)

Output arguments

* hmm: a structure with the estimated HMM-MAR model (see below for further specification)
* Gamma: a (no. of time points X no. of states) matrix containing the state time courses. Note that if the MAR order is higher than 0, Gamma has less rows than X because the first _order_ time points of each trial do not have an associated state time course estimation. 
* Xi: a (no. of time points X no. of states X no. of states) matrix joint probability of past and future states conditioned on data. Xi has one row less per trial than Gamma. 
* vpath: a (no. of time points X 1) vector with the Viterbi path. 
* GammaInit: the state time courses used after initialisation
* residuals: if the model is trained on the residuals (which happens if some of the connections have been clamped to a global value so that they do not drive the states), the value of such residuals
* fehist: historial of the free energy, with one element per iteration of the variational inference.

The structure _options_ has, or can have, the following fields: 

* K: maximum number of HMM states (mandatory, with no default)
* Fs: Sampling frequency (default to 1) 
* covtype: choice of the covariance matrix of the noise 
** hola 
* order: maximum order of the MAR model; if zero, an HMM with Gaussian observations is trained (mandatory, with no default).


**Semisupervised prediction** is done using the standard _hmmmar()_ function, but the first argument _data_ is instead specified as a struct, with fields X (time series, no. of time points X no. of channels) and C (states, no. of time points X no. of states). Some rows of C will be vectors with values between 0 and 1, and summing up to 1. These will be interpreted as fixed values of the state time courses and will remain unmodified. The rest of the elements of C must be specified as NaN, indicating that the state time courses must be estimated at these time points. Note that if the MAR order is higher than 0, the first _order_ rows of each trial of C will be ignored. 