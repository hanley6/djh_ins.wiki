We created a ROS package to test the djh_ins package ([www.ros.org/](http://www.ros.org/)).
***
## Installing ROS Package

```
cd workspace/djh_ins/test_module
catkin_make --source workspace/djh_ins/test_module/test
source devel/setup.bash
```
Note that the ``workspace'' is a general directory workspace and not necessarily the catkin_ws commonly used for ROS packages.
***
## Running ROS Package
```
roslaunch djh_ins_test test_set.launch
```
