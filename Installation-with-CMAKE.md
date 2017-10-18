djh_ins can be easily installed with CMAKE.

***
First, we must [install CMAKE](https://cmake.org/install/).
***
**Install Eigen 3.**

```
apt-get install libeigen3-dev
```
***
**Install the djh_ins package.**

```
cd workspace
git clone https://github.com/hanley6/djh_ins
cd djh_ins
mkdir build
cd build
cmake ..
make
```