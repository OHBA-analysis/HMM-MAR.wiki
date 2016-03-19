Some basic examples of the basic HMM-MAR toolbox functionality are next provided. First we initialise the parameters.

    addpath(genpath('.')) % assuming we are in the HMM-MAR directory
    K = 4; % number of states
    ndim = 3; % number of channels
    N = 10; % number of trials
    T = 2000 * ones(N,1); % number of data points

We create a HMM-MAR structure, with Gaussian observations (order equal to 0)

    hmmtrue = struct();
    hmmtrue.K = K;
    hmmtrue.state = struct();
    hmmtrue.train.covtype = 'full';
    hmmtrue.train.zeromean = 0;
    hmmtrue.train.order = 0;
    hmmtrue.train.orderoffset = 0;
    hmmtrue.train.timelag = 1;
    hmmtrue.train.exptimelag = 0;
    hmmtrue.train.S = ones(ndim);
    hmmtrue.train.Sind = ones(1,ndim);
    hmmtrue.train.multipleConf = 0;

    for k = 1:K
        hmmtrue.state(k).W.Mu_W = rand(1,ndim);
        hmmtrue.state(k).Omega.Gam_rate = randn(ndim) + eye(ndim);
        hmmtrue.state(k).Omega.Gam_rate = 0.1 * 1000 * ...
        hmmtrue.state(k).Omega.Gam_rate' * hmmtrue.state(k).Omega.Gam_rate;
        hmmtrue.state(k).Omega.Gam_shape = 1000;
    end

    hmmtrue.P = ones(K,K) + 100 * eye(K); %rand(K,K);
    for j=1:K,
        hmmtrue.P(j,:) = hmmtrue.P(j,:) ./ sum(hmmtrue.P(j,:));
    end;
    hmmtrue.Pi = ones(1,K); %rand(1,K);
    hmmtrue.Pi = hmmtrue.Pi./sum(hmmtrue.Pi);

We now generate some data

    [X,T,Gammatrue] = simhmmmar(T,hmmtrue,[]);
    for d=1:ndim, 
        X(:,d) = smooth(X(:,d)); 
    end % doing some smoothing

We flip some channels

    Flips = binornd(1,0.2,N,3);
    unflipped_X = X; 
    for n = 1:N
        if mean(Flips(in,:))>0.5 % we force to be more unflipped than flipped
            Flips(in,:) = 1 - Flips(in,:);
        end
        for d = 1:ndim
            ind = (1:T(in)) + sum(T(1:in-1));
            if Flips(in,d) 
                X_Flip(ind,d) = -X_Flip(ind,d);
            end
        end
    end    
