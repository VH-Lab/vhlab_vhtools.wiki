# **Basic User installation:**

Basic users should follow these steps (Mac, Linux, Windows):

1. Make sure you have git installed on your machine. Mac and Linux systems should already have git. On Windows machines, [please ensure you have installed with the option to run git from the command line](https://github.com/bower/bower/wiki/Troubleshooting).
2. Install [node](http://nodejs.org/)
3. Install our package manager, [Bower](https://bower.io/), by running the following on the command line: `npm install -g bower`
4. On a command line, navigate to your [Userpath]/Documents/MATLAB folder. Then type `mkdir tools` and `bower install vhlab_vhtools` (where [Userpath is your pathname on your machine; could be C:\Users\myusername\Documents\MATLAB on a PC, or /Users/myusername/Documents/MATLAB on a Mac).
5. In Matlab, type `edit startup.m`. Add the line `run(['tools' filesep 'vhlab_vhtools' filesep 'vhtools_startup.m])`. Save this file to your [Userpath]/Documents/MATLAB folder. Then re-open Matlab and you should be all set.

***

# Developer installation:
