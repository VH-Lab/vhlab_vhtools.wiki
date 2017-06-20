# **Basic User installation:**

Basic users should follow these steps (Mac, Linux, Windows):

1. Make sure you have git installed on your machine. Mac and Linux systems should already have git. On Windows machines, [please ensure you have installed with the option to run git from the command line](https://github.com/bower/bower/wiki/Troubleshooting).
2. Install [node](http://nodejs.org/)
3. Install our package manager, [Bower](https://bower.io/), by running the following on the command line: `npm install -g bower`
4. On a command line, navigate to your `[_Userpath_]/Documents/MATLAB` folder. Then type `bower install https://github.com/VH-Lab/vhlab_vhtools --config.directory=tools` (where _Userpath_ is your pathname on your machine; could be `C:\Users\myusername\Documents\MATLAB` on a PC, or `/Users/myusername/Documents/MATLAB` on a Mac).
5. In Matlab, type `edit startup.m`. Add the line `run(['tools' filesep 'vhlab_vhtools' filesep 'vhtools_startup.m'])`. Save this file to your `[_Userpath_]/Documents/MATLAB` folder. Then re-open Matlab and you should be all set.

***

# Developer installation:

If you want to edit our code and post changes back to the distribution, we recommend installing our tools directly from github. At the present time, Bower our package manager strips all of the `.git` developer information from its packages. So please do the following:

1. On a command line, navigate to your `[_Userpath_]/Documents/MATLAB` folder. Then type `mkdir tools` and `cd tools` to navigate into the tools directory. ([_Userpath_ is your pathname on your machine; could be `C:\Users\myusername\Documents\MATLAB` on a PC, or `/Users/myusername/Documents/MATLAB` on a Mac). 
2. Run the following: 

    `git clone https://github.com/VH-Lab/vhlab_vhtools`

    `git clone https://github.com/VH-Lab/vhlab_Spike2Scripts`

    `git clone https://github.com/VH-Lab/vhlab_mlapp_AnimalMonitor`

    `git clone https://github.com/VH-Lab/vhlab_mlapp_RunExperiment`

    `git clone https://github.com/VH-Lab/vhlab_mlapp_TwoPhoton`

    `git clone https://github.com/VH-Lab/vhlab_mltbx_NewStim`

    `git clone https://github.com/VH-Lab/vhlab_mltbx_SeminarSchedule`

    `git clone https://github.com/VH-Lab/vhlab_mltbx_matlibraries`

    `git clone https://github.com/VH-Lab/vhlab_mltbx_toolbox`

    `git clone https://github.com/VH-Lab/vhlab_publishedstudies`

    `git clone https://github.com/VH-Lab/vhlab_thirdparty`

3. In Matlab, type edit startup.m. Add the line `run(['tools' filesep 'vhlab_vhtools' filesep 'vhtools_startup.m'])`. Save this file to your `[_Userpath_]/Documents/MATLAB` folder. Then re-open Matlab and you should be all set.

4. VH Lab members working on unpublished code probably want to follow [these instructions](https://sites.google.com/site/vhlabinternalsite/computers-1/software/data-analysis-for-projects) to download our private library. (Don't worry, world, these will become public quickly! Unless it's garbage, then you will be spared having to read it.) 
