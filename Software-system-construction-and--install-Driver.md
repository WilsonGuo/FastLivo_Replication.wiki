这次教程我们来看软件层面，相关环境和驱动配置的安装
（该教程代码地址：https://gitee.com/gwmunan/fast-livo_-reproduction）
系统要求：

    Ubuntu18.04 
    ROS melodic
  以上系统环境和ROS请自行安装

主要要做的事情：
![输入图片说明](https://foruda.gitee.com/images/1714479809833418208/78010579_506465.png "Screenshot from 2024-04-30 20-22-57.png")

另外：

![输入图片说明](https://foruda.gitee.com/images/1714479838542380663/16ad9c2a_506465.png "Screenshot from 2024-04-30 20-23-06.png")

驱动安装：
一、STM32固件烧录

[固件包地址](https://github.com/sheng00125/LIV_handhold/tree/main/stm32_timersync-open)

可以使用Keil 打开和烧录

二、Mid360 驱动包

[livox_ros_driver2](https://github.com/Livox-SDK/livox_ros_driver2)

[Livox-SDK2 ](https://github.com/Livox-SDK/Livox-SDK2)

将以上两个包下载到我们的ros工作目录下：如 livo_driver_ws/src

```
git clone https://github.com/Livox-SDK/livox_ros_driver2.git ws_livox/src/livox_ros_driver2
```


```
git clone https://github.com/Livox-SDK/Livox-SDK2.git
```

等待两个功能包下载完成：

先编译和安装Livox-SDK2

```
$ cd ./Livox-SDK2/
$ mkdir build
$ cd build
$ cmake .. && make -j
$ sudo make install
```

接下来编译 livox_ros_driver2：

```
$ cd ./livox_ros_driver2/
$ source /opt/ros/melodic/setup.sh
$ ./build.sh ROS1
```

这时候，由于运行了build.sh 脚本，会编译livo_driver_ws整个目录下的功能包
等待编译完成即可

 _注意：此时不能在livo_driver_ws目录下，用catkin_make来直接编译_ 

 **另外，在测试完雷达可以正常工作后，请修改launch_ROS1/msg_MID360.launch
将里面的xfer_format的属性值改为：1** 

 **因为 fast livo中使用的是livo的自定义点云数据格式，并非常规的pointcloud2格式** 

 说明：
xfer_format 设置点云格式
0 – 览沃 pointcloud2(PointXYZRTL) 点云格式
1 – 览沃自定义点云数据格式
2 – PCL库中标准 pointcloud2(pcl::PointXYZI) 点云格式

还有另外一处要修改或确认：


config/MID360_config.json 中

host_net_info中的IP地址
lidar——configs中的IP地址

这两处的IP地址要对应，否则会无法与Mid360建立通讯
地址可以通过配套的客户端 Livox Viewer2 进行查看

三、海康相机 驱动包 与配置
由于海康相机没用提供配套的ROS驱动包，Fast Livo作者也提供了对应的ROS驱动包：

[mvs_ros_pkg](https://github.com/sheng00125/LIV_handhold)

但是这个是针对原NUC的X86驱动，不适合Jetson，因此无法直接使用

其实幸好有第三方做了对应的ROS适配，推荐使用：[HIKROBOT-MVS-CAMERA-ROS
](https://github.com/luckyluckydadada/HIKROBOT-MVS-CAMERA-ROS)

[海康Camera MVS Linux SDK二次开发封装ROS packge过程记录
](https://blog.csdn.net/weixin_41965898/article/details/116801491
)

使用起来比较简单


四、Fast LIVO的安装

[官网](https://github.com/hku-mars/FAST-LIVO)

1.依赖库：

PCL>=1.6，按照PCL安装。

Eigen>=3.3.4，按照Eigen安装。

OpenCV>=3.2，按照Opencv安装。（这里建议OpenCV安装3.2版本，避免后续很多麻烦）

2. Sophus

```
git clone https://github.com/strasdat/Sophus.git
cd Sophus
git checkout a621ff
mkdir build && cd build && cmake ..
make
sudo make install
```

3.Vikit


```
cd catkin_ws/src
git clone https://github.com/uzh-rpg/rpg_vikit.git

```

第二和第三点，可能会有不少问题，需要耐心解决


4.构建


```
cd ~/catkin_ws/src
git clone https://github.com/hku-mars/FAST-LIVO
cd ../
catkin_make
source ~/catkin_ws/devel/setup.bash

```

编译错误汇总：
1.error：缺少point6D.h这个文件
或
fatal error: fast_livo/States.h: 没有那个文件或目录

这是因为fast livo中引用了自定义的消息体，但没有处理好引用的细节，这个问题不大，多次编译几次即可，不用改任何代码

2.找不到livox_ros_driver

因为fast livo中引用的还是livox_ros_driver第一版，而我们已经替换为livox_ros_driver2，所以在代码中做查找替换livox_ros_driver为livox_ros_driver2即可



