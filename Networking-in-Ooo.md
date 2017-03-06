Read [this tutorial](http://nootrix.com/software/ros-networking/) first and understand it. You will need to configure both your laptop and turtlebot (if the turtlebot was not configured for you already). Our router will create a wireless network (with SSID Land of Ooo) and assign all turtlebots static ip addresses. Keep in mind, that all our turtlebots have a default username ***glob*** and password (***mathematical***).

1) On your laptop run:
```
sudo gedit /etc/hosts
```
and copy paste (add to the end of file) this:
```
10.0.0.2        finn
10.0.0.3        jake
10.0.0.4        bmo
10.0.0.5        gunter
```
2) Make sure both your laptop and your turtlebot is connected to ***Land of Ooo*** Wi-Fi. From this point, all commands will be given for *finn*, so **DO NOT** forget to substitute *finn* with the actual hostname of your turtlebot. Open your console (*Alt-Ctrl-T*) and run:
```
ping finn
```
You should see responses like:
```
64 bytes from finn (10.0.0.2): icmp_seq=1 ttl=64 time=8.60 ms
64 bytes from finn (10.0.0.2): icmp_seq=2 ttl=64 time=6.05 ms
64 bytes from finn (10.0.0.2): icmp_seq=3 ttl=64 time=4.79 ms
```
3) Now you should have full connectivity between your laptop and turtlebot. If you are facing issues, try [this](http://wiki.ros.org/ROS/NetworkSetup) manual. Open your terminal and run:
```
ssh glob@finn
```
Input the password (***mathematical***) and you should get access to the turtlebot shell. 

4) Now it is time to update your *~/.bashrc*
```
gedit ~/.bashrc
```
Add those two lines:
```
export ROS_HOSTNAME=$(hostname )
export ROS_MASTER_URI=http://finn:11311
```
After that, you will not be able to run *roscore* on your laptop, as *roscore* will be running on the turtlebot. Comment out the ```export ROS_MASTER_URI ...``` line to be able to run ROS on your laptop again. **DO NOT** forget to return this line when you work with turtlebot!

5) Verify that the turtlebot *~/.bashrc* has:
```
export ROS_HOSTNAME=finn
export ROS_MASTER_URI=http://finn:11311
```
That means that the *roscore* will be running on *finn* (change that for other turtlebots).
Note, that in the proper configuration, all *ROS_HOSTNAME* variables are set to the actual host name, while all *ROS_MASTER_URI* variables are the same and point to the ROS master (in our case it is turtlebot).

6) Teleoperate your turtlebot. Ssh to the turtlebot, then run the driver:
```
roslaunch turtlebot_bringup minimal.launch --screen
```
Turtlebot should beep. If it does not, check out [this](http://wiki.ros.org/turtlebot_bringup/Tutorials/indigo/TurtleBot%20Bringup) tutorial. Now **without** opening an ssh connection **(on your laptop!)** run:
```
roslaunch turtlebot_teleop keyboard_teleop.launch
```
You should be able to control your turtlebot from your keyboard. At this point, you can kill the teleop node and run your actual code!

7) If you can not control the turtlebot from your laptop, but it works through ssh then your laptop does not know its own ip address. Edit *your* .bashrc and try this ugly workaround (replace your previous ROS_HOSTNAME):
```
export ROS_HOSTNAME=$(ifconfig | grep -Po '(?<=inet addr:)10[.0-9]+' )
```