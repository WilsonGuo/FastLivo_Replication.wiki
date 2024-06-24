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


 **总结：** 
1.Fast Livo复现过程相对复杂，前后耗时6周左右（结构打印+硬件组装+驱动调试+标定+同步+适配+采集数据+效果比对与参数调优），但最终也算达标

2.要做好标定（内、外参），对于点云上色是否准确至关重要

3.除此之外，多传感器同步也异常重要，直接决定视觉里程计和雷达里程计是否可以正确融合，而不是负优化

  同步不良，极易造成odom跑飞。
  ![输入图片说明](https://foruda.gitee.com/images/1717550424355858177/b4f373a5_506465.jpeg "微信图片_20240605092004.jpg")

4.目前Fast Livo对于Arm板载电脑的支持还不是太好，建议直接用X86电脑（例如NUC）
