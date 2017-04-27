The next shows some basic examples of the basic HMM-MAR toolbox functionality. 
This is similar to what's in the file example.m.
Additionally, the file run_HMMMAR.m contains some typical settings that can be used in real data. 

Initialising the parameters:

    addpath(genpath('.')) % assuming we are in the HMM-MAR directory
    K = 4; % number of states
    ndim = 3; % number of channels
    N = 10; % number of trials
    Fs = 200;
    T = 2000 * ones(N,1); % number of data points

Creating a HMM-MAR structure, with Gaussian observations (order equal to 0):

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

Generating some data:

    [X,T,Gammatrue] = simhmmmar(T,hmmtrue,[]);
    for d=1:ndim, 
        X(:,d) = smooth(X(:,d)); 
    end % doing some smoothing

Flipping some channels:

    Flips = binornd(1,0.2,N,3);
    unflipped_X = X; 
    for n = 1:N
        if mean(Flips(n,:))>0.5 % we force to be more unflipped than flipped
            Flips(n,:) = 1 - Flips(n,:);
        end
        for d = 1:ndim
            ind = (1:T(n)) + sum(T(1:n-1));
            if Flips(n,d) 
                X(ind,d) = -X(ind,d);
            end
        end
    end 

Using the sign disambiguity to unflip them:

    options_sf = struct(); 
    options_sf.maxlag = 10; 
    options_sf.noruns = 20; 
    options_sf.nbatch = 3;
    options_sf.verbose = 1;
    flips = findflip(X,T,options_sf);
    X = flipdata(X,T,flips);

Compare the estimated flipping and the flipping that we generated earlier

    flips
    Flips

Training an HMM-MAR model:

    options = struct();
    options.K = K; 
    options.Fs = Fs; 
    options.covtype = 'full';
    options.order = 6;
    options.DirichletDiag = 2; 
    options.zeromean = 0;
    options.verbose = 1;

    [hmm, Gamma,Xi] = hmmmar(X,T,options);
    plot(fehist,'k', 'LineWidth',3)

Using cross-validation to assess this configuration of parameters:

    [mcv,cv] = cvhmmmar(X,T,options);

Getting the different components of the free energy:

    FrEn = evalfreeenergy(X,T,Gamma,Xi,hmm);  
    sum(FrEn)

Note that the free energy we obtained this way is not the same than we got in the training.
That is because the hmmmar() function by default standardised the data for each subject
(see _options.standarise_), whereas, in this call to _evalfreeenergy()_, the data have not
been standardise.

Getting the parametric MAR spectra:

    options.Fs = Fs; 
    options.completelags = 1;
    options.MLestimation = 1; 
    options.order = 20; % increase the order
    options.p = 0.01;
    spectral_info = hmmspectramar(X,T,[],Gamma,options);

Plotting the MAR spectra:

    for k=1:2
        subplot(1,2,k)
        plot(spectral_info.state(k).f,spectral_info.state(k).psd(:,1,1),'k', 'LineWidth',3)
    end

Getting the non-parametric spectra:

    options_mt = struct('Fs',Fs);
    options_mt.fpass = [1 48];
    options_mt.tapers = [4 7];
    options_mt.p = 0;
    options_mt.win = 500;
    options_mt.Gamma = Gamma;
    spectral_info = hmmspectramt(X,T,Gamma,options_mt);

Plotting the non-parametric spectra:

    for k=1:2
        subplot(1,2,k)
        plot(spectral_info.state(k).f,spectral_info.state(k).psd(:,1,1),'k')
    end