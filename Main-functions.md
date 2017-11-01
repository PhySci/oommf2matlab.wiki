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