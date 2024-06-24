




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