1.  Download [HROS1-Framework](https://github.com/Interbotix/HROS1-Framework)
2. Goto HROS1-Framework/Linux 
3. Replace the "project" directory with one from this directory. 
4. Go HROS1-Framework/Linux/project/rme
    you will see a motion_4096.bin file. This file is the original .bin file from one of the robots. copy this file to 
    `../../Data/` if there is already a file there replace it. 
    When running RME, it will use this file as its source. This file ALREADY has many motions. We can use reuse some of the 
    motions.
5. You should see RME file. If not run make.
6. In step 7 column set the Time(x 8msec) to 100. Put the cursor at Time and type `set 100`
7. Running this version of rme will give you a new command. The command will allow you to record motions faster. To use it 
   * type `autorecord` this will start recording process. Note that the screen might get messed up but the process is running. 
   * position the robot is the pose you want the press `enter` to capture the pose(When enter is pressed, it auto save the capture command).
   * Repeat the process as many times as you want.
   * Once you're done type `d` and then `enter` to leave the automated process. 
   * Type `re' to refresh the screen. 

8. To make the robot walk, there is already a script provided for us. Look under `../project/Motions script/`.



