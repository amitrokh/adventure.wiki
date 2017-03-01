Read [this tutorial](http://nootrix.com/software/ros-networking/) first and understand it. You will need to configure both your laptop and turtlebot (if the turtlebot was not configured for you already). Our router will create a wireless network (with SSID Land of Ooo) and assign all turtlebots static ip addresses. Keep in mind, that all our turtlebots have a default username ***glob*** and password (***mathematical***).

1) On your laptop, execute:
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
2) Make sure both your laptop and your turtlebot is connected to ***Land of Ooo*** Wi-Fi. From this point, all commands will be given for *finn*, so **DO NOT** forget to substitute *finn* with the actual hostname of your turtlebot. Open your console (*Alt-Ctrl-T*) and issue:
```
ping finn
```
You should see responses like:
```
64 bytes from finn (10.0.0.2): icmp_seq=1 ttl=64 time=8.60 ms
64 bytes from finn (10.0.0.2): icmp_seq=2 ttl=64 time=6.05 ms
64 bytes from finn (10.0.0.2): icmp_seq=3 ttl=64 time=4.79 ms
```
3) Now you should have full connectivity between your laptop and turtlebot. If you are facing issues, try [this](http://wiki.ros.org/ROS/NetworkSetup) manual. Open your terminal and issue:
```
ssh glob@finn
```
Input the password (***mathematical***) and you should get access to the turtlebot shell. 



