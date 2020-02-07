# Within QEMU

On the Linux system, ensure that the own host's name in resolved by adding

127.0.0.1	<HOSTNAME>.localdomain		<HOSTNAME>

to the /etc/hosts file, and set up the environment with

`
export ROS_ROOT=/opt/ros

export ROS_DISTRO=indigo

export ROS_PACKAGE_PATH=/opt/ros/indigo/share

export PATH=$PATH:/opt/ros/indigo/bin

export LD_LIBRARY_PATH=/opt/ros/indigo/lib

export PYTHONPATH=/opt/ros/indigo/lib/python2.7/site-packages

export ROS_MASTER_URI=http://localhost:11311

export CMAKE_PREFIX_PATH=/opt/ros/indigo

touch /opt/ros/indigo/.catkin
`


Finally, you can start roscore with

`roscore`