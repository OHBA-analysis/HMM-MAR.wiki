### HMM-MAR model estimation

The estimation of the HMM-MAR model is done through the function _hmmmar()_

`[hmm, Gamma, Xi, vpath, GammaInit, residuals, fehist] = hmmmar (data,T,options)`

Input arguments

* data: a matrix containing the time series (no. of time points X no. of channels)


*Semisupervised prediction* is done using the standard _hmmmar()_ function, but the first argument _data_ is instead specified as a struct, with fields X (time series, no. of time points X no. of channels) and C (states, no. of time points X no. of states). Some rows of C will be vectors with values between 0 and 1, and summing up to 1. These will be interpreted as fixed values of the state time courses and will remain unmodified. The rest of the elements of C must be specified as NaN, indicating that the state time courses must be estimated at these time points. Note that if the MAR order is higher than 0, the first _order_ rows of each trial of C will be ignored. 