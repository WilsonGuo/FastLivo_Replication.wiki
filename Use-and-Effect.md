上节教程，我们已经安装了从官方github上下载Fast Livo功能包，当然这只是第一步；
接下来，为了适配mid360这个相对较新的雷达（Fast Livo开源时候mid360还没上市），我们需要进行一些源码层面的改动；
最后，一些基本的参数（如传感器内外参如何填充，点云过滤参数，线程数如何设置等等）设置也需要说明清楚。

![输入图片说明](https://foruda.gitee.com/images/1717556502142999981/28325a19_506465.png "wechat_2024-06-05_110108_343.png")
![输入图片说明](https://foruda.gitee.com/images/1717556334967387513/65f870a8_506465.png "wechat_2024-06-04_203425_408.png")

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





