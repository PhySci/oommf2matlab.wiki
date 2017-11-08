Here main functions of the package will be described.

## scanFolder
Scan folder, read results of micromagetic simulations and  files, save data to MatLab files.

#### Parameters (default values in brackets):
* path - path to the folder (current folder)
* deleteFiles - delete raw data (false)
* showMemory - show memory consumption (false) 
* makeFFT  - calculate FFT (false)
* fileBase - first common part of files' name
* fileExt  - file extenstion () %TODO допилить и поставить по умолчанию значения от muMax
* value    - which physical value (magnetization - "M" or magnetic field - "H") do you want to read and process? (M)   
* destination - folder to save results (current folder)

Example:
  Read in the current folder all files of the form "m_***.ovf", delete them, save data to matlab files Mx.mat, My.mat, Mz.mat:

    sim.scanFolder(pwd,'fileBase','m_','fileExt','ovf','deleteFiles',true);

## makeFFT
Calculate and save FFT tranformation of magnetization (or magnetic field) from time to frequency domain. 

#### Parameters (default values in brackets):
* background - subtract background? For instance, ground magnetization state. (true)      
* chunk      - process data chuck by chunck?  (false)
* proj       - projection FFT will be calculated for (xyz)
* windFunc   - apply window function (false)
* value      - which physical calculate FFT for: M - magnetization, H - magnetic field (M)
* destination - folder to save FFT (current folder)
* source '    - folder to read data from (current folder)

Important!!! Ground magnetization state should be saved as "static.stc" in the current folder. 

Example:
 Calculate and save FFT for X and Z projections of magnetization with background subtraction.

    sim.makeFFT('background',true,'proj','xz')

As a result, FFT files "MxFFT.mat" and "MzFFT.mat" will appear in the current folder. 

##  plotDispersion

Plot 2D map (wavevector-frequency) of dispersion relation for one projection of magnetization (or magnetic field). The method uses precalculated FFT in time domain (i.e. files MxFFT.mat, MyFFT.mat, MzFFT.mat) and "params.mat".

#### Parameters (default values in brackets):
* xRange, yRange, zRange - range of x, y and z coordinates consequently. Each parameter is a couple of integer numbers of cells [firsCell, lastCell]. These three parameters allow on to plot dispersion relation for a certain part of the model only. As a default, dispersion map for the whole system will be plotted.
* freqLimit - couple of numbers which define the lowest and highest frequencies of the dispersion map (in GHz). Setting of wide frequency limit allows to save time.  Default value is [0, 50].
* waveLimit - couple of numbers which define the smallest and biggest wavevectors of the dispersion map (in rad/mkm).  Default value is [0 700].
* proj - projection of magnetization (or magnetic field) to plot. Possible values are x, y, z or inp. Default value is z.
* saveAs - filename to save dispersion map as a picture. The map will be saved in two formats: "*.png" and "*.fig". Default value (empty string) cancels saving.   
* saveMatAs - filename to save dispersion map as a numeric array in "*.mat" file. It is useful option for postprocessing of the dispersion map. Default value (empty string) cancels saving.
* interpolate  - interpolation (smoothing) of the map. (false)
* direction    - direction along which the dispersion is calculated. Possible values are x, y and z. Default is x. 
* scale        - scale of the map intensity. Possible values are 'log' (logarithmic scale, i.e. dB) or 'norm' (linear scale). Default is 'log'.
* normalize  - normalize intensity of the map on the minimum value (true).
* windowFunc - apply window function for FFT tranformation along spatial dimension (false)
* value      - physical value to plot dispersion map for. Possible values are 'M' (magnetization) or 'H' (magnetic field). Default value is 'M'.
* zAverage    - average Fourier amplitudes BEFORE FFT along spatial coordinates. May slightly decrease noise level and suppress antisymmetric mode. Default is 'false'.

Example: 
    sim.plotDispersion('value','M','freqLimit',[0 400], 'proj','x','waveLimit',[-700 700])

[[img/dispMxLog.png]] Example of dispersion map, obtained with plotDispersion method.
