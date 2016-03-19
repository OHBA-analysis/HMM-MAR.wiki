Some basic examples of the basic HMM-MAR toolbox functionality are next provided. First we initialise the parameters.

    addpath(genpath('.')) % assuming we are in the HMM-MAR directory
    K = 4; % number of states
    ndim = 3; % number of channels
    N = 10; % number of trials
    T = 2000*ones(N,1); % number of data points
    epsilon = 0.1; % level of noise
    StatePermanency = 100; % factor for the diagonal of the transtion matrix

We now generate some data from an HMM with Gaussian observations

    hmmtrue = struct();
    hmmtrue.K = K;
    hmmtrue.state = struct();
    hmmtrue.train.covtype = 'full';
    hmmtrue.train.zeromean = 0;
    hmmtrue.train.order = 0;
    hmmtrue.train.orderoffset = 0;
    hmmtrue.train.timelag = 1;
    hmmtrue.train.exptimelag = 0;
    hmmtrue.train.S =ones(ndim);
    hmmtrue.train.Sind = ones(1,ndim);
    hmmtrue.train.multipleConf = 0;

    for k = 1:K
        hmmtrue.state(k).W.Mu_W = rand(1,ndim);
        hmmtrue.state(k).Omega.Gam_rate = randn(ndim) + eye(ndim);
        hmmtrue.state(k).Omega.Gam_rate = epsilon * 1000 * ...
        hmmtrue.state(k).Omega.Gam_rate' * hmmtrue.state(k).Omega.Gam_rate;
        hmmtrue.state(k).Omega.Gam_shape = 1000;
    end

    hmmtrue.P = ones(K,K) + StatePermanency * eye(K); %rand(K,K);
    for j=1:K,
        hmmtrue.P(j,:)=hmmtrue.P(j,:)./sum(hmmtrue.P(j,:));
    end;
    hmmtrue.Pi = ones(1,K); %rand(1,K);
    hmmtrue.Pi=hmmtrue.Pi./sum(hmmtrue.Pi);

    [X,T,Gammatrue] = simhmmmar(T,hmmtrue,[]);
    for d=1:ndim, X(:,d) = smooth(X(:,d)); end % doing some smoothing


