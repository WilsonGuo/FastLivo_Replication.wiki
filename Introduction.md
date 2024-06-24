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

