Here main functions of the package will be described.

## scanFolder
Scan folder, read results of micromagetic simulations and  files, save data to MatLab files.

#### Parameters (default values in brakets):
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