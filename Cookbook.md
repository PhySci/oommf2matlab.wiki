Here I will share my receipts for cooking of micromagnetic simulations.

### Preliminary work
Lets suppose you have already installed the package (if not yet, [do it](/PhySci/oommf2matlab/wiki/Installation) right now) and finished simulation. Now, we have to do some preliminary preparation.

1. Open in Matlab the folder where raw micromagnetic results are.

2. Create the instance of class OOMMF_sim

     sim = OOMMF_sim;

   You will see message "OOMMF_sim object was created" if everything is fine.

3. Convert raw data into MatLab files using [scanFolder](/PhySci/oommf2matlab/wiki/Main-functions#scanfolder) method:

     sim.scanFolder(pwd,'fileBase','m_','fileExt','ovf')   

     Here we suppose that name of raw files looks like "m_01234.ovf". Result of function execution is four MatLab files - _Mx.mat_, _My.mat_, _Mz.mat_ with 4D arrays (in format [time, x, y, z]) of magnetization projections  and _params.mat_ file with extracted parameters of the micromagnetic model.

4. If you intend to plot dispersion map or spatial distribution of spin wave intensity etc, then [make FFT](/PhySci/oommf2matlab/wiki/Main-functions#makefft) in time domain:

    sim.makeFFT('background',true,'proj','z')
    
    Here FFT was calculated for Z projection of magnetization with background subtraction. Result of function execution is _MzFFT.mat_ file with 4D array (in format [frequency, x, y, z]) complex component of FFT.
 