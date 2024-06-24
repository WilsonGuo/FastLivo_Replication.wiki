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

对场景有一定要求（沦落清晰的边角线+光线对比明显），操作上要求较高

该最终结果会是一个extrinsic.txt的文件：
![输入图片说明](https://foruda.gitee.com/images/1715063094993516124/425391ee_506465.png "Screenshot from 2024-05-07 14-24-39.png")

是个4*4的齐次变换矩阵

![输入图片说明](https://foruda.gitee.com/images/1715063258741939610/9246ceb8_506465.png "wechat_2024-05-07_142711_752.png")


方案二：有目标标定

[velo2cam_calibration](https://github.com/beltransen/velo2cam_calibration/blob/master/HOWTO.md)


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
