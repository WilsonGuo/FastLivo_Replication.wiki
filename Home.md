背景

香港大学MaRS实验室非常高产且质量上乘，FAST-LIVO是他们发表在IROS 2022的工作，这是LiDAR + IMU+ 相机的多传感器融合方案。
入选2022年度十大最佳SLAM开源算法

Fast-LIVO成果的一句话概况：

“ **一个极其高效的，抵抗各种极端退化环境，可达像素级精度，首个可以用到UAV自动导航的激光雷达-视觉-惯性里程计，并可以实时重建高精度彩色点云地图** ”

Fast-Livo
![输入图片说明](https://foruda.gitee.com/images/1714307456356505966/3cc5bf21_506465.png "屏幕截图")

1. 一个紧凑的lidar惯性视觉里程计框架，它建立在两个直接且紧密耦合的里程计系统上:LIO子系统和VIO子系统。这两个子系统通过将各自的激光雷达或可视化数据与imu融合，共同估计系统状态。
1. 一个直接高效的VIO子系统，最大限度地重用LIO子系统中构建的点云图。具体来说，地图中的点会与之前观测到的图像块关联，通过最小化直接光度误差，将点投影到新图像上来对齐其姿态（因此是完整的系统状态）。VIO子系统中的LiDAR点云重用避免了视觉特征的提取，三角化以及优化，并在测量层面上将两个传感器耦合起来。
1. 本系统实现了开源，可以在Intel或ARM处理器上实时运行，并支持多线旋转激光雷达和具有完全不同扫描模式的新兴固态激光雷达。

和港科大的VINS-Fusion 在原理上有些类似（LIO和VIO双系统）

Fast-Livo github开源地址，[点这里](https://github.com/hku-mars/FAST-LIVO)

Fast-Livo2 github开源地址，[点这里](https://github.com/hku-mars/FAST-LIVO2) 预计2024年开源

复现节奏安排

1. 设备配置与组装
1. 环境搭建与驱动调试
1. 硬件同步
1. 多传感器标定（相机与雷达）
1. 运行Fast-Livo
1. 效果调优

该教程代码地址：https://gitee.com/gwmunan/fast-livo_-reproduction

![输入图片说明](https://foruda.gitee.com/images/1714307500320175006/a19930d1_506465.png "屏幕截图")


![输入图片说明](https://foruda.gitee.com/images/1717496461026713328/d541d0e4_506465.png "wechat_2024-06-04_182035_464.png")


![输入图片说明](https://foruda.gitee.com/images/1717504512179342311/6aa591f3_506465.png "wechat_2024-06-04_203425_408.png")







参考
[硬件连接官方指导说明](https://github.com/sheng00125/LIV_handhold/tree/main)
该教程代码地址：https://gitee.com/gwmunan/fast-livo_-reproduction

差异点：
1.用Mid360代替Avia
2.用Jetson（ARM）代替NUC （X86）

软件或驱动层面需要做一些针对性的改动

### 硬件设备：


![输入图片说明](https://foruda.gitee.com/images/1714302119411088910/89666b47_506465.png "Screenshot from 2024-04-28 19-01-42.png")


组装效果：
![输入图片说明](https://foruda.gitee.com/images/1714302576306573846/73183db5_506465.png "Screenshot from 2024-04-28 19-07-26.png")

说明：
![输入图片说明](https://foruda.gitee.com/images/1714302832581754074/cdee9a2d_506465.png "Screenshot from 2024-04-28 19-13-32.png")

关于时间硬同步：https://zhuanlan.zhihu.com/p/646137909
变种方案：https://www.jianshu.com/p/d4b5cf3c1475
STM32改造：https://bbs.huaweicloud.com/blogs/367173


 **硬件同步原理连接方案：** 
![输入图片说明](https://foruda.gitee.com/images/1714007101841518195/55b5587b_506465.png "屏幕截图")
硬件同步原理：
![![输入图片说明](https://foruda.gitee.com/images/1714007123135616822/307403f4_506465.png "屏幕截图")](https://foruda.gitee.com/images/1714007116511745374/ea46f4be_506465.png "屏幕截图")

---

### STM32板子说明：

![输入图片说明](https://foruda.gitee.com/images/1714304919558371005/81aecdff_506465.png "Screenshot from 2024-04-28 19-47-44.png")

![输入图片说明](https://foruda.gitee.com/images/1714305002402889548/f3f53cc2_506465.png "Screenshot from 2024-04-28 19-47-25.png")

STM32的TX（PA9）输出内容：
（可以将PA9与Gnd线接到TTL转USB板子上，插上电脑用串口助手验证数据输出内容是否正确）
![输入图片说明](https://foruda.gitee.com/images/1714009524215203325/f0ccfe8a_506465.png "屏幕截图")

另外，STM32需要供电（5V或3.3V，注意引脚要对应）

补充
GPRMC数据标准格式如下：

     $GPRMC,014600.00,A,2237.496474,N,11356.089515,E,0.0,225.5,310518,2.3,W,A*23

内容说明：
```
field 0：$GPRMC, 格式ID，表示该格式为建议的最低特定GPS / TRANSIT数据（RMC）推荐最低定位信息
field 1: UTC时间, 格式hhmmss.ssss，代表时分秒.毫秒
field 2: 状态 A:代表定位成功 V:代表定位失败 
field 3: 纬度 ddmm.mmmmmm 度格式（如果前导位数不足，则用0填充）
field 4: 纬度 N(北纬)  S(南纬)
field 5: 经度 dddmm.mmmmmm 度格式（如果前导位数不足，则用0填充）
field 6: 经度 E(东经) W(西经)
field 7: 速度（也为1.852 km / h）
field 8: 方位角，度（二维方向，等效于二维罗盘）
field 9: UTC日期 DDMMYY 天月年
field 10: 磁偏角（000-180）度，如果前导位数不足，则用0填充）
field 11: 磁偏角方向E =东W =西
field 12: 模式，A =自动，D =差分，E =估计，AND =无效数据（3.0协议内容）
field 13: 校验和

```

注意：在Fast Livo中这里的校验和，在STM32中是固定的，然后在Aiva相机驱动中做了屏蔽校验功能（容易造成数据错乱或数据值跳变现象），
在我们这个项目中，该数据直接传到Mid360雷达中，由雷达固件处理，雷达固件我们无法修改，因此此处的校验和需要按要求恢复

原有雷达SDK驱动：

![输入图片说明](https://foruda.gitee.com/images/1716427482412949035/f2a5c9f2_506465.png "Screenshot from 2024-05-23 09-24-11.png")

STM32修改如下：


```




vu16 varl=0;
vu16 var_Exp=0;
vu16 global_time;
char snum[7];
vu16 shorttt=0;

char gprmcStr[7]="$GPRMC,";
int chckNum=0;
char chckNumChar[2];

int ss=0;
int mm=0;
int hh=0;

unsigned char result;
int i;
int checkNum(const char *gprmcContext)
{
    if (gprmcContext == NULL) 
    {
        return -1;
    }

    result = gprmcContext[1];

    for (i = 2; gprmcContext[i] != '*' && gprmcContext[i] != '\0'; i++)
    {
        result ^= gprmcContext[i];
    }

    if (gprmcContext[i] != '*') 
    {
        printf("No '*' found in the string.\n");
        return -1;
    }

    //printf("Final result before returning: %02X\n", result);
    return result;
}

char value_1[100]="";
char value_2[100]="";
char value_time[10]="";

char test[100]="$GPRMC,004015,A,2812.0498,N,11313.1361,E,0.0,180.0,150122,3.9,W,A*";
void TIM3_IRQHandler(void)  
{


		if (TIM_GetITStatus(TIM3, TIM_IT_Update) != RESET)
		{
		TIM_ClearITPendingBit(TIM3, TIM_IT_Update  );  
		LED1=!LED1;
		TIM2->CNT=TIM2->ARR/2;

		PCout(13)=0;
		}
		
		
		//global_time++;
		//shorttt=0;
		//sprintf(snum, "%06d", global_time); 
		//snum[6]=0;
		//printf("$GPRMC,");
	        //printf(snum);
		//printf(".00,A,2237.496474,N,11356.089515,E,0.0,225.5,310518,2.3,W,A*23\n");
		

		
		//************************************* add *********************************************
		//UTCtime format: hhmmss
		
                if(ss<59){
			 ss++;
		}else{
			 ss=0;
			 if(mm<59){
				 mm++;
			 }else{
				 mm=0;
				 if(hh<23){
					 hh++;
				 }else{
					 hh=0;
				 }
			 }
		}
		
              sprintf(value_2, "%s%02d%02d%02d%s", gprmcStr, hh, mm, ss, ".00,A,2237.496474,N,11356.089515,E,0.0,225.5,230520,2.3,W,A*");
	      strcpy(value_1,value_2);
	      chckNum =checkNum(value_1);
	      sprintf(chckNumChar, "%02X", chckNum);
	      printf("%s", value_2);
              printf("%s\n", chckNumChar);
	 

}
```

### Mid360接线


Mid360线序说明：
（接口型号：M12）
![输入图片说明](https://foruda.gitee.com/images/1714007137893666303/499e5f24_506465.png "屏幕截图")

其中：
4.5.6.7接RJ45网口的TX+，TX-，RX+，RX-，传输点云数据
1.2 接电源正、负极（电压范围：9~27V），供电
10 接STM32的PA9引脚，获取GPS时间同步信息
8  接STM32的PB5引脚，获取1HZ的PWM信号




![输入图片说明](https://foruda.gitee.com/images/1715072925554958841/fb209f25_506465.png "Screenshot from 2024-05-07 17-06-50.png")

Mid360的标定原点在相机最顶部
![输入图片说明](https://foruda.gitee.com/images/1715073030653676617/24ec2ac4_506465.png "Screenshot from 2024-05-07 17-07-11.png")
![输入图片说明](https://foruda.gitee.com/images/1714007146054471299/04895f0d_506465.png "屏幕截图")


组合导航模块只将GPRMC-Tx输出引脚接入雷达，而PPS秒脉冲由单片机提供，相机的触发脉冲也由单片机分频提供。相机和雷达的秒以上绝对时间由组合导航提供(雷达的帧已经有了GNSS绝对时间-秒以上)，秒以下时间对齐到单片机秒脉冲。

• 可以支持多相机多雷达，且相机的频率可调。

• 时间同步精度有限，受限于单片机的时钟精度，但胜在方案简单有效，可直接实时运行。

• 存在系统上电时间误差，即单片机输出秒脉冲是在系统上电后，会有很小的上电延迟，不像组合导航的秒脉冲是严格对齐到原子钟的。

• 存在与组合导航GPRMC绝对时间的误差，是因为单片机的秒脉冲是上电就开启的。但是如果不需要对齐到绝对时间上，是不影响的。

这个硬件时间同步装置可以优化：接收GNSS信号或者使用NTP server，对齐到绝对时间上，将秒脉冲和相机触发脉冲控制在绝对时间域上。

![输入图片说明](https://foruda.gitee.com/images/1714007479174371712/1b00ee30_506465.png "屏幕截图")

同步成功的判断标准,如下图显示所示：
LivoxViewer显示
![输入图片说明](https://foruda.gitee.com/images/1716447552620545282/bf220451_506465.png "1716447533864.png")

### 相机接线


MV-CA013-21UC参数：
![输入图片说明](https://foruda.gitee.com/images/1714305434783180073/785bed0b_506465.png "Screenshot from 2024-04-28 19-56-37.png")

需要购买线材：
Basler相机6Pin触发线，主要从外接获取PWM信号，触发相机拍摄
![输入图片说明](https://foruda.gitee.com/images/1714305691985782521/7ded831d_506465.png "Screenshot from 2024-04-28 20-01-18.png")

其中：
USB接JetsonNX的USB3.0口（传输数据和供电）
2 接STM32的PA1引脚，获取外部10HZ的PWM信号

这里要提前用MVS 客户端修改相机配置，改为外部硬件触发方式
具体可以参考：[相机指导手册](https://www.hikrobotics.com/cn2/source/vision/document/2024/4/26/%E6%B5%B7%E5%BA%B7%E6%9C%BA%E5%99%A8%E4%BA%BAUSB3.0%E5%B7%A5%E4%B8%9A%E9%9D%A2%E9%98%B5%E7%9B%B8%E6%9C%BA%E7%94%A8%E6%88%B7%E6%89%8B%E5%86%8CV3.0.0_20231021_10427.pdf)


### Jetson接线：

![输入图片说明](https://foruda.gitee.com/images/1714306338505793049/a9811625_506465.png "Screenshot from 2024-04-28 20-12-02.png")

硬件连线图完整：
![输入图片说明](https://foruda.gitee.com/images/1714007324314286824/14984e5b_506465.jpeg "微信图片_20240425090814.jpg")

支架可以自己设计或参考[官网](https://github.com/sheng00125/LIV_handhold/tree/main)



上节课我们已经组装好了硬件，这次教程我们来看软件层面，相关环境和驱动配置的安装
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
![输入图片说明](https://foruda.gitee.com/images/1714487980111852653/3b0ac3ad_506465.png "Screenshot from 2024-04-30 22-38-44.png")

![输入图片说明](https://foruda.gitee.com/images/1714487850709040420/8ddc3517_506465.png "Screenshot from 2024-04-30 22-34-19.png")

![输入图片说明](https://foruda.gitee.com/images/1714488035252777328/71f226bd_506465.png "Screenshot from 2024-04-30 22-39-10.png")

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
![输入图片说明](https://foruda.gitee.com/images/1714487703082666790/bf511e91_506465.png "Screenshot from 2024-04-30 22-33-49.png")
地址可以通过配套的客户端 Livox Viewer2 进行查看

三、海康相机 驱动包 与配置
由于海康相机没用提供配套的ROS驱动包，Fast Livo作者也提供了对应的ROS驱动包：

[mvs_ros_pkg](https://github.com/sheng00125/LIV_handhold)

![输入图片说明](https://foruda.gitee.com/images/1714482657106721544/1afee183_506465.png "Screenshot from 2024-04-30 21-10-27.png")

但是这个是针对原NUC的X86驱动，不适合Jetson，因此无法直接使用

其实幸好有第三方做了对应的ROS适配，推荐使用：[HIKROBOT-MVS-CAMERA-ROS
](https://github.com/luckyluckydadada/HIKROBOT-MVS-CAMERA-ROS)

[海康Camera MVS Linux SDK二次开发封装ROS packge过程记录
](https://blog.csdn.net/weixin_41965898/article/details/116801491
)
![输入图片说明](https://foruda.gitee.com/images/1714488068769749519/473c843e_506465.png "Screenshot from 2024-04-30 22-34-05.png")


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


在运行Fast Livo前最重要的工作有两项：
1.时间同步
2.传感器参数标定
这两项工作也决定了最终Fast Livo所呈现出来的效果品质。
（该教程代码地址：https://gitee.com/gwmunan/fast-livo_-reproduction）
时间同步，我们已经在第一个教程中做了详细的说明，这里采取的是硬件同步的方式
本节教程将教会大家如何对传感器（相机和雷达）进行内外参标定

 **一、相机内参标定** 

   **Camera Calibration** 
    [wiki地址](http://wiki.ros.org/camera_calibration)
      是ROS提供的一个用于单目或者双目相机标定的包，可以十分方便地使用。使用的标定板是棋盘格(Chessboard)，而非AprilTag。官网见这里。其实在官网上写了，这个包基于OpenCV实现，原理是一样的。在官网给出了利用它标定单目和双目相机的例子，感兴趣可以参考。

1.安装标定功能包

`sudo apt install ros-$ROS_DISTRO-camera-calibration`

打印棋盘格：可直接下载此文件并打印（原尺寸居中）出来：棋盘格标定板
![输入图片说明](https://foruda.gitee.com/images/1715053758395370238/eb64c8b1_506465.png "Screenshot from 2024-05-07 11-49-01.png")
标定原理：
![输入图片说明](https://foruda.gitee.com/images/1715053645154880517/240c05a2_506465.png "屏幕截图")

启动标定：
a.打开相机节点：

```
roslaunch /home/wilson/livox_driver_ws/src/hikrobot_camera/launch/hikrobot_camera.launch

```

b.打开标定节点：
```
rosrun camera_calibration cameracalibrator.py --size 8x6 --uare 0.102 image:=/left_camera/image
```

c.按照提示移动

![输入图片说明](https://foruda.gitee.com/images/1715054142904848969/c22473ad_506465.png "屏幕截图")

不停移动，等”CALIBRATE”按钮变绿以后，就可以点击标定了。这里需要注意的是，拍摄的时间不能太长，帧率不能太高，不然添加的影像太多，标定过程会非常慢。一般建议添加的Sample个数不要超过100，不然标定可能就比较慢了。

d.结果保存
点击”CALIBRATE”按钮之后等待一会，标定就完成了，如下图所示
![输入图片说明](https://foruda.gitee.com/images/1715054472374669115/01bd9e83_506465.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1715054802580506020/f67c7c45_506465.png "wechat_2024-05-07_120615_653.png")
可以看到窗口中的”SAVE”和”COMMIT”按钮都变绿了。并且终端中也输出了标定好的相关参数。我们点击”SAVE”按钮，稍微等待几秒，即可保存标定好的结果。标定结果默认保存在/tmp/calibrationdata.tar.gz，我们手动拷贝出来即可。内容包含参数文件和标定用到的影像，如下图所示。

![输入图片说明](https://foruda.gitee.com/images/1715054851760662190/48416b24_506465.png "屏幕截图")


 **二、外参标定** 

相机和雷达的外参标定，这里有两种方案：
方案一：无目标标定

[livox_camera_calib](https://github.com/hku-mars/livox_camera_calib/tree/master)

litar_camera_calib是无目标环境中高分辨率 LiDAR（例如 Livox）和相机之间的强大、高精度外部校准工具。我们的算法可以在室内和室外场景中运行，并且只需要场景中的边缘信息。如果场景合适，我们可以达到类似于甚至超越基于目标的方法的像素级精度。

![输入图片说明](https://foruda.gitee.com/images/1715062341021492673/1c5adf85_506465.png "Screenshot from 2024-05-07 14-12-05.png")

对场景有一定要求（沦落清晰的边角线+光线对比明显），操作上要求较高

该最终结果会是一个extrinsic.txt的文件：
![输入图片说明](https://foruda.gitee.com/images/1715063094993516124/425391ee_506465.png "Screenshot from 2024-05-07 14-24-39.png")

是个4*4的齐次变换矩阵

![输入图片说明](https://foruda.gitee.com/images/1715063258741939610/9246ceb8_506465.png "wechat_2024-05-07_142711_752.png")
方案二：有目标标定

[velo2cam_calibration](https://github.com/beltransen/velo2cam_calibration/blob/master/HOWTO.md)

![输入图片说明](https://foruda.gitee.com/images/1715062708722438267/b4525f27_506465.png "屏幕截图")

[使用指导](https://blog.csdn.net/weixin_43807148/article/details/122277036)

参考步骤：

```
启动相机：
roslaunch /home/wilson/livox_driver_ws/src/hikrobot_camera/launch/hikrobot_camera.launch

检视相机识别：
roslaunch velo2cam_calibration mono_pattern.launch camera_name:=/left_camera image_topic:=/left_camera/image frame_name:=hikrobot_camera

启动雷达：
roslaunch /home/wilson/livox_driver_ws/src/livox_ros_driver2/launch_ROS1/mid360.launch

检视雷达识别：
roslaunch velo2cam_calibration lidar_pattern.launch cloud_topic:=/livox/lidar

配合过滤参数调节：
rosrun rqt_reconfigure rqt_reconfigure

启动标定节点：
roslaunch /home/wilson/livox_driver_ws/src/velo2cam_calibration-master/launch/registration.launch
```

相对无目标标定，在操作性和易用性上更佳

标定结果：
在launch文件夹下面生成文件：
calibrated_tf.launch
![输入图片说明](https://foruda.gitee.com/images/1715063382110319848/3f946ec3_506465.png "wechat_2024-05-07_142924_955.png")

![输入图片说明](https://foruda.gitee.com/images/1715063838614901427/567e36be_506465.png "Screenshot from 2024-05-07 14-36-56.png")


![输入图片说明](https://foruda.gitee.com/images/1715063658750854420/53ffc3e5_506465.png "Screenshot from 2024-05-07 14-33-15.png")

补充相机原始坐标系：

![输入图片说明](https://foruda.gitee.com/images/1715064131647022853/57d0acc9_506465.png "Screenshot from 2024-05-07 14-41-49.png")

相机的原始坐标系是Z轴向前，X轴向左，Y轴向下的，这里结果文件做了一个相机代理坐标系，rotated_hikrobot_camera，以方便与ROS坐标系对齐
当然TF的转换关系满足不了我们的需要，4*4的齐次矩阵才是我们的目标，添加以下节点，用来转换两者关系


```
#include <ros/ros.h>
#include <Eigen/Dense>
#include <tf/transform_broadcaster.h>
#include <tf/message_filter.h>
#include <tf/transform_listener.h>
#include <pcl_conversions/pcl_conversions.h>
#include <pcl_ros/transforms.h>
int main(int argc, char** argv){
  ros::init(argc, argv, "my_tf_listener");
  ros::NodeHandle node;
  

  tf::TransformListener listener;  

 
  ros::Rate rate(10.0);
  while (node.ok()){

    tf::StampedTransform transform_lidar2cam;
    //监听包装在一个try-catch块中以捕获可能的异常
    try{

    //创建一个StampedTransform对象存储变换结果数据
    tf::StampedTransform transform_lidar;
    tf::StampedTransform transform_cam;
      listener.lookupTransform("/livox_frame", "/rotated_hikrobot_camera",
                               ros::Time(0), transform_lidar);
      listener.lookupTransform("/rotated_hikrobot_camera", "/hikrobot_camera",
                               ros::Time(0), transform_cam);

       std::cout << "********************frame_id_:"  <<std::endl;
    
       std::cout <<transform_lidar.frame_id_  <<std::endl;
            
      Eigen::Matrix4f lidar2cam;
      Eigen::Matrix4f cam2cam;
      pcl_ros::transformAsMatrix(transform_lidar, lidar2cam);   //直接得到矩阵
      pcl_ros::transformAsMatrix(transform_cam, cam2cam);   //直接得到矩阵
      std::cout << "final2:"  <<std::endl;
      std::cout << (cam2cam*lidar2cam).inverse()  <<std::endl;

    }
    catch (tf::TransformException &ex) {
      ROS_ERROR("%s",ex.what());
      ros::Duration(1.0).sleep();
      continue;
    }

    rate.sleep();
  }
  return 0;
};

```

生成结果如下所示：

![输入图片说明](https://foruda.gitee.com/images/1715064619515684465/2ea758b4_506465.png "wechat_2024-05-07_144943_025.png")

至此，外参标定结束

结论：
velo2cam_calibration 目前针对mid360这种半固态雷达，适配性还是不太好，精度有待确认



上节教程，我们已经安装了从官方github上下载Fast Livo功能包，当然这只是第一步；
接下来，为了适配mid360这个相对较新的雷达（Fast Livo开源时候mid360还没上市），我们需要进行一些源码层面的改动；
最后，一些基本的参数（如传感器内外参如何填充，点云过滤参数，线程数如何设置等等）设置也需要说明清楚。

（该教程代码地址：https://gitee.com/gwmunan/fast-livo_-reproduction）
![输入图片说明](https://foruda.gitee.com/images/1717556502142999981/28325a19_506465.png "wechat_2024-06-05_110108_343.png")
![输入图片说明](https://foruda.gitee.com/images/1717556334967387513/65f870a8_506465.png "wechat_2024-06-04_203425_408.png")
![输入图片说明](https://foruda.gitee.com/images/1717556390165361732/c7b7d79d_506465.png "wechat_2024-06-04_182035_464.png")

![输入图片说明](https://foruda.gitee.com/images/1715049315530077762/21cc87f7_506465.png "屏幕截图")

一，先看源码改动
在路径：src/preprocess.cpp 的67行，即 函数avia_handler（）中，修改后内容如下所示：


```

void Preprocess::avia_handler(const livox_ros_driver2::CustomMsg::ConstPtr &msg)
{
 pl_surf.clear();
  pl_corn.clear();
  pl_full.clear();
  double t1 = omp_get_wtime();
  int plsize = msg->point_num;
  
  // cout<<"plsie: "<<plsize<<endl;
  uint valid_num = 0;

  pl_corn.reserve(plsize);
  pl_surf.reserve(plsize);
  pl_full.resize(plsize);

  for(int i=0; i<N_SCANS; i++)
  {
    pl_buff[i].clear();
    pl_buff[i].reserve(plsize);
  }
  
  if (feature_enabled)
  {
    for(uint i=1; i<plsize; i++)
    {
      if((msg->points[i].line < N_SCANS) && ((msg->points[i].tag & 0x30) == 0x10 || (msg->points[i].tag & 0x30) == 0x00))
      {
        pl_full[i].x = msg->points[i].x;
        pl_full[i].y = msg->points[i].y;
        pl_full[i].z = msg->points[i].z;
        pl_full[i].intensity = msg->points[i].reflectivity;
        pl_full[i].curvature = msg->points[i].offset_time / float(1000000); //use curvature as time of each laser points

        bool is_new = false;
        if((abs(pl_full[i].x - pl_full[i-1].x) > 1e-7) 
            || (abs(pl_full[i].y - pl_full[i-1].y) > 1e-7)
            || (abs(pl_full[i].z - pl_full[i-1].z) > 1e-7))
        {
          pl_buff[msg->points[i].line].push_back(pl_full[i]);
        }
      }
    }
    static int count = 0;
    static double time = 0.0;
    count ++;
    double t0 = omp_get_wtime();
    for(int j=0; j<N_SCANS; j++)
    {
      if(pl_buff[j].size() <= 5) continue;
      pcl::PointCloud<PointType> &pl = pl_buff[j];
      plsize = pl.size();
      vector<orgtype> &types = typess[j];
      types.clear();
      types.resize(plsize);
      plsize--;
      for(uint i=0; i<plsize; i++)
      {
        types[i].range = sqrt(pl[i].x * pl[i].x + pl[i].y * pl[i].y);
        vx = pl[i].x - pl[i + 1].x;
        vy = pl[i].y - pl[i + 1].y;
        vz = pl[i].z - pl[i + 1].z;
        types[i].dista = sqrt(vx * vx + vy * vy + vz * vz);
      }
      types[plsize].range = sqrt(pl[plsize].x * pl[plsize].x + pl[plsize].y * pl[plsize].y);
      give_feature(pl, types);
      // pl_surf += pl;
    }
    time += omp_get_wtime() - t0;
    printf("Feature extraction time: %lf \n", time / count);
  }
  else
  {
    for(uint i=1; i<plsize; i++)
    {
      if((msg->points[i].line < N_SCANS) && ((msg->points[i].tag & 0x30) == 0x10 || (msg->points[i].tag & 0x30) == 0x00))
      {
        valid_num ++;
        if (valid_num % point_filter_num == 0)
        {
          pl_full[i].x = msg->points[i].x;
          pl_full[i].y = msg->points[i].y;
          pl_full[i].z = msg->points[i].z;
          pl_full[i].intensity = msg->points[i].reflectivity;
          pl_full[i].curvature = msg->points[i].offset_time / float(1000000); // use curvature as time of each laser points, curvature unit: ms

          if(((abs(pl_full[i].x - pl_full[i-1].x) > 1e-7) 
              || (abs(pl_full[i].y - pl_full[i-1].y) > 1e-7)
              || (abs(pl_full[i].z - pl_full[i-1].z) > 1e-7))
              && (pl_full[i].x * pl_full[i].x + pl_full[i].y * pl_full[i].y + pl_full[i].z * pl_full[i].z > (blind * blind)))
          {
            pl_surf.push_back(pl_full[i]);
          }
        }
      }
    }
  }
  printf("feature extraction time: %lf \n", omp_get_wtime()-t1);
}
```

    说明：该方法主要是为了处理已接收的Avia雷达的每一帧数据，

    Fast Livo支持 Avia、oust64 和velodyne这三款雷达，由于mid360和Avia是同一家，理论上处理方法相同或类似，这里参照了Fast Lio2中对mid360的适配代码


另外一处：
在路径：src/laserMapping.cpp 中，修改publish_frame_world_rgb（）方法，修改后如下：


```
void publish_frame_world_rgb(const ros::Publisher & pubLaserCloudFullRes, lidar_selection::LidarSelectorPtr lidar_selector)
{
    uint size = pcl_wait_pub->points.size();
    PointCloudXYZRGB::Ptr laserCloudWorldRGB(new PointCloudXYZRGB(size, 1));
    if(img_en)
    {
        laserCloudWorldRGB->clear();
        for (int i=0; i<size; i++)
        {
            PointTypeRGB pointRGB;
            pointRGB.x =  pcl_wait_pub->points[i].x;
            pointRGB.y =  pcl_wait_pub->points[i].y;
            pointRGB.z =  pcl_wait_pub->points[i].z;
            
            //-------------------------------------------删除或屏蔽这两行
            // V3D p_w(pcl_wait_pub->points[i].x, pcl_wait_pub->points[i].y, pcl_wait_pub->points[i].z);
            // V2D pc(lidar_selector->new_frame_->w2c(p_w));
           
             //-------------------------------------------替换为以下3行代码
            V3D p_w(pcl_wait_pub->points[i].x, pcl_wait_pub->points[i].y, pcl_wait_pub->points[i].z);
            V3D pf(lidar_selector->new_frame_->w2f(p_w)); if (pf[2] < 0) continue;
            V2D pc(lidar_selector->new_frame_->w2c(p_w));

            if (lidar_selector->new_frame_->cam_->isInFrame(pc.cast<int>(),0))
            {
                // cv::Mat img_cur = lidar_selector->new_frame_->img();
                cv::Mat img_rgb = lidar_selector->img_rgb;
                V3F pixel = lidar_selector->getpixel(img_rgb, pc);
                pointRGB.r = pixel[2];
                pointRGB.g = pixel[1];
                pointRGB.b = pixel[0];
                laserCloudWorldRGB->push_back(pointRGB);
            }

        }

    }
    if (1)//if(publish_count >= PUBFRAME_PERIOD)
    {
        sensor_msgs::PointCloud2 laserCloudmsg;
        if (img_en)
        {
            // cout<<"RGB pointcloud size: "<<laserCloudWorldRGB->size()<<endl;
            pcl::toROSMsg(*laserCloudWorldRGB, laserCloudmsg);
        }
        else
        {
            pcl::toROSMsg(*pcl_wait_pub, laserCloudmsg);
        }
        laserCloudmsg.header.stamp = ros::Time::now();//.fromSec(last_timestamp_lidar);
        laserCloudmsg.header.frame_id = "camera_init";
        pubLaserCloudFullRes.publish(laserCloudmsg);
        publish_count -= PUBFRAME_PERIOD;
        // pcl_wait_pub->clear();
    }
    // mtx_buffer_pointcloud.unlock();
}
```

    说明：
    由于Avia和mid360的FOV 不同，以上改动是为了过滤有效的FOV可视角度内有效的点云，避免出现image与点云重叠错配的问题



二、Fast Livo的参数使用

 **（本教程中，所有的Topic都保持和原作者一致，后文不在说明）** 


1.相机内参
Fast Livo中使用的是从yaml文件中读取相机内参的方式，并非从camera_info之类的Topic中获取，

因此，第一步要填充相机内参，在config目录下，效仿camera_pinhole_resize.yaml文件

![输入图片说明](https://foruda.gitee.com/images/1715050385310921854/804b95d6_506465.png "Screenshot from 2024-05-07 10-52-39.png")


新建一个yaml文件：camera_pinhole_hk.yaml，填充如下
![输入图片说明](https://foruda.gitee.com/images/1715050591721530189/5588e9c6_506465.png "wechat_2024-05-07_105530_440.png")
cam_width 和 cam_height改为自己相机的宽和高

对应关系说明：（下图为ROS中常用的camera-calibration功能包输出的标定后的相机内参）
![输入图片说明](https://foruda.gitee.com/images/1715050930076037344/ec3f04b1_506465.png "wechat_2024-05-07_110143_442.png")

2.相机外参
在config目录下，效仿avia_resize.yaml文件，新建文件 mid360.yaml，填充内容如下：
![输入图片说明](https://foruda.gitee.com/images/1715051776414694663/d6013bde_506465.png "wechat_2024-05-07_111509_864.png")

此外相机类型和线束的修改：
![输入图片说明](https://foruda.gitee.com/images/1715051961530808714/484ae3d3_506465.png "wechat_2024-05-07_111838_217.png")

    说明：
    lidar_type保持1：Avia类型，（Avia和mid360是一个系列）


三、Fast Livo使用
在launch目录下，效仿mapping_avia.launch， 新建mapping_mid360.launch文件

```
<launch>
<!-- Launch file for Livox Mid360 LiDAR -->

	<arg name="rviz" default="true" />

	<rosparam command="load" file="$(find fast_livo)/config/mid360.yaml" />

	<node pkg="fast_livo" type="fastlivo_mapping" name="laserMapping" output="screen" >
		<rosparam file="$(find fast_livo)/config/camera_pinhole_hk.yaml" />
	</node>

	<group if="$(arg rviz)">
		<node launch-prefix="nice" pkg="rviz" type="rviz" name="rviz" args="-d $(find fast_livo)/rviz_cfg/loam_livox.rviz" />
	</group>
	<node pkg="image_transport" type="republish" name="republish" args="compressed in:=/left_camera/image raw out:=/left_camera/image" output="screen" respawn="true"/>


</launch> 

```


准备好之后，重新camke_caikin以下目录，和source以下环境


```
roslaunch /home/wilson/fast_livo_ws/src/FAST-LIVO/launch/mapping_mid360.launch
```
----

### Q&A

影响彩色点云成像质量的要素：同步性和标定

1.保证硬件同步源头数据的正确性，和接口连接正确
  验证方法：
  A. 相机要验证图像数据发布频率是否是10hz，是否是通过硬件触发所发布的10hz
  B. Mid360保证GPRMC数据的正确性和PPS触发信号的正确性
  针对这一块，需要补充说明：
  GPRMC数据标准格式如下：

     $GPRMC,014600.00,A,2237.496474,N,11356.089515,E,0.0,225.5,310518,2.3,W,A*23

内容说明：
```
field 0：$GPRMC, 格式ID，表示该格式为建议的最低特定GPS / TRANSIT数据（RMC）推荐最低定位信息
field 1: UTC时间, 格式hhmmss.ssss，代表时分秒.毫秒
field 2: 状态 A:代表定位成功 V:代表定位失败 
field 3: 纬度 ddmm.mmmmmm 度格式（如果前导位数不足，则用0填充）
field 4: 纬度 N(北纬)  S(南纬)
field 5: 经度 dddmm.mmmmmm 度格式（如果前导位数不足，则用0填充）
field 6: 经度 E(东经) W(西经)
field 7: 速度（也为1.852 km / h）
field 8: 方位角，度（二维方向，等效于二维罗盘）
field 9: UTC日期 DDMMYY 天月年
field 10: 磁偏角（000-180）度，如果前导位数不足，则用0填充）
field 11: 磁偏角方向E =东W =西
field 12: 模式，A =自动，D =差分，E =估计，AND =无效数据（3.0协议内容）
field 13: 校验和

```
![输入图片说明](https://foruda.gitee.com/images/1717549529294660722/290bc00c_506465.png "wechat_2024-06-05_090507_194.png")
注意：在Fast Livo中这里的校验和，在STM32中是固定的，然后在Aiva相机驱动中做了屏蔽校验功能（容易造成数据错乱或数据值跳变现象），
在我们这个项目中，该数据直接传到Mid360雷达中，由雷达固件处理，雷达固件我们无法修改，因此此处的校验和需要按要求恢复

原有雷达SDK驱动：

![输入图片说明](https://foruda.gitee.com/images/1716427482412949035/f2a5c9f2_506465.png "Screenshot from 2024-05-23 09-24-11.png")

STM32修改如下：


```




vu16 varl=0;
vu16 var_Exp=0;
vu16 global_time;
char snum[7];
vu16 shorttt=0;

char gprmcStr[7]="$GPRMC,";
int chckNum=0;
char chckNumChar[2];

int ss=0;
int mm=0;
int hh=0;

unsigned char result;
int i;
int checkNum(const char *gprmcContext)
{
    if (gprmcContext == NULL) 
    {
        return -1;
    }

    result = gprmcContext[1];

    for (i = 2; gprmcContext[i] != '*' && gprmcContext[i] != '\0'; i++)
    {
        result ^= gprmcContext[i];
    }

    if (gprmcContext[i] != '*') 
    {
        printf("No '*' found in the string.\n");
        return -1;
    }

    //printf("Final result before returning: %02X\n", result);
    return result;
}

char value_1[100]="";
char value_2[100]="";
char value_time[10]="";

char test[100]="$GPRMC,004015,A,2812.0498,N,11313.1361,E,0.0,180.0,150122,3.9,W,A*";
void TIM3_IRQHandler(void)  
{


		if (TIM_GetITStatus(TIM3, TIM_IT_Update) != RESET)
		{
		TIM_ClearITPendingBit(TIM3, TIM_IT_Update  );  
		LED1=!LED1;
		TIM2->CNT=TIM2->ARR/2;

		PCout(13)=0;
		}
		
		
		//global_time++;
		//shorttt=0;
		//sprintf(snum, "%06d", global_time); 
		//snum[6]=0;
		//printf("$GPRMC,");
	        //printf(snum);
		//printf(".00,A,2237.496474,N,11356.089515,E,0.0,225.5,310518,2.3,W,A*23\n");
		

		
		//************************************* add *********************************************
		//UTCtime format: hhmmss
		
                if(ss<59){
			 ss++;
		}else{
			 ss=0;
			 if(mm<59){
				 mm++;
			 }else{
				 mm=0;
				 if(hh<23){
					 hh++;
				 }else{
					 hh=0;
				 }
			 }
		}
		
              sprintf(value_2, "%s%02d%02d%02d%s", gprmcStr, hh, mm, ss, ".00,A,2237.496474,N,11356.089515,E,0.0,225.5,230520,2.3,W,A*");
	      strcpy(value_1,value_2);
	      chckNum =checkNum(value_1);
	      sprintf(chckNumChar, "%02X", chckNum);
	      printf("%s", value_2);
              printf("%s\n", chckNumChar);
	 

}
```
同步成功的判断标准,如下图显示所示：
LivoxViewer显示
![输入图片说明](https://foruda.gitee.com/images/1716447552620545282/bf220451_506465.png "1716447533864.png")

----

同步效果验证：

前提准备：
1.找一个带有带状灯光或发光体的场景（如室内天花板上的灯带）
2.将相机的曝光时间调整至5ms或更低，保证光线够暗，弱化场景内其他物体，凸显灯带轮廓。
3.启动Fast Livo，观察RVIZ中变化

场景图示意
![输入图片说明](https://foruda.gitee.com/images/1717416825667193222/fd9d7831_506465.png "Screenshot from 2024-06-03 19-52-25.png")

切换到顶视图
![输入图片说明](https://foruda.gitee.com/images/1717416855462244375/e043000f_506465.png "Screenshot from 2024-06-03 19-47-27.png")

来回摇动设备（十次左右），白色点为实时雷达点云
![输入图片说明](https://foruda.gitee.com/images/1717416898657028024/6c793061_506465.png "Screenshot from 2024-06-03 19-48-56.png")
![输入图片说明](https://foruda.gitee.com/images/1717416948957732583/44c03914_506465.png "Screenshot from 2024-06-03 19-49-13.png")

观察灯带周边边缘是否糊掉，来判断同步是否达标，边缘清晰无杂点（或极少杂点）证明同步良好，否则同步不达标
![输入图片说明](https://foruda.gitee.com/images/1717417113375019556/faae1536_506465.png "xiaoguo.png")

2.相机的曝光时间要做控制，建议10ms上下，提升图像处理效率，更利于同步

3.相机的内参标定要保证，相机与Mid360的外参标定也要捕捉最优解，详见[本页面](https://gitee.com/gwmunan/ros2/wikis/%E5%AE%9E%E6%88%98%E6%95%99%E7%A8%8B/Fast-LIVO%E5%A4%8D%E7%8E%B0%E4%B9%8B%E8%81%94%E5%90%88%E6%A0%87%E5%AE%9A)

可以采用多场景数据采集和标定，尽量多的捕捉特征点，提高标定精度

外参标定后效果对比：

![输入图片说明](https://foruda.gitee.com/images/1717414711826845060/8a28177a_506465.png "wechat_2024-06-03_193811_647.png")


 **总结：** 
1.Fast Livo复现过程相对复杂，前后耗时6周左右（结构打印+硬件组装+驱动调试+标定+同步+适配+采集数据+效果比对与参数调优），但最终也算达标
2.要做好标定（内、外参），对于点云上色是否准确至关重要
3.除此之外，多传感器同步也异常重要，直接决定视觉里程计和雷达里程计是否可以正确融合，而不是负优化
  同步不良，极易造成odom跑飞。
  ![输入图片说明](https://foruda.gitee.com/images/1717550424355858177/b4f373a5_506465.jpeg "微信图片_20240605092004.jpg")
4.目前Fast Livo对于Arm板载电脑的支持还不是太好，建议直接用X86电脑（例如NUC）
5.发现[Fast Livo2](https://github.com/hku-mars/FAST-LIVO2)的Github上又有新的动态了，放出了很多预览图片
![输入图片说明](https://foruda.gitee.com/images/1717550851720419758/e43f8cbd_506465.png "wechat_2024-06-05_092707_875.png")
![输入图片说明](https://foruda.gitee.com/images/1717550946765416806/75ed4210_506465.png "wechat_2024-06-05_092846_399.png")
 效果明显比当前版本更惊艳，同时我们相信在成功复现完Fast Livo后，更有底气去等待Fast Livo2的开源！未来可期！










