# Installation:

We recommend installing our tools directly from github.

1. On a command line, navigate to your `[_Userpath_]/Documents/MATLAB` folder. Then type `mkdir tools` and `cd tools` to navigate into the tools directory. ([_Userpath_ is your pathname on your machine; could be `C:\Users\myusername\Documents\MATLAB` on a PC, or `/Users/myusername/Documents/MATLAB` on a Mac). 
2. Run the following: 

    `git clone https://github.com/VH-Lab/vhlab_vhtools`

    `git clone https://github.com/VH-Lab/vhlab-Spike2Scripts-Spike2`

    `git clone https://github.com/VH-Lab/vhlab-AnimalMonitor-matlab`

    `git clone https://github.com/VH-Lab/vhlab-RunExperiment-matlab`

    `git clone https://github.com/VH-Lab/vhlab-TwoPhoton-matlab`

    `git clone https://github.com/VH-Lab/vhlab-NewStim-matlab`

    `git clone https://github.com/VH-Lab/vhlab-SeminarSchedule-matlab`

    `git clone https://github.com/VH-Lab/vhlab-library-matlab`

    `git clone https://github.com/VH-Lab/vhlab-toolbox-matlab`

    `git clone https://github.com/VH-Lab/vhlab-publishedstudies`

    `git clone https://github.com/VH-Lab/vhlab-thirdparty-matlab`

3. In Matlab, type edit startup.m. Add the line `run([userpath filesep 'tools' filesep 'vhlab_vhtools' filesep 'vhtools_startup.m'])`. Save this file to your `[_Userpath_]/Documents/MATLAB` folder. Then re-open Matlab and you should be all set.

4. VH Lab members working on unpublished code probably want to follow [these instructions](https://sites.google.com/site/vhlabinternalsite/computers-1/software/data-analysis-for-projects) to download our private library. (Don't worry, world, these will become public quickly! Unless it's garbage, then you will be spared having to read it.) 
