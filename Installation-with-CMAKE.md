djh_ins can be easily installed with CMAKE.

***
First, we must [install CMAKE](https://cmake.org/install/).
***
Install Eigen 3.

```
apt-get install libeigen3-dev
```


```
cd workspace
git clone https://github.com/hanley6/brg_vio.git
catkin_make --source workspace/brg_vio
source devel/setup.bash
```