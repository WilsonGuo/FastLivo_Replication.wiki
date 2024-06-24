### References
[Official Hardware Connection Guide](https://github.com/sheng00125/LIV_handhold/tree/main)
Tutorial Code Address: [https://gitee.com/gwmunan/fast-livo_-reproduction](https://gitee.com/gwmunan/fast-livo_-reproduction)

### Differences:
1. Replace Avia with Mid360

Some software or driver modifications are required.

### Hardware:

![Hardware Components](https://foruda.gitee.com/images/1714302119411088910/89666b47_506465.png "Screenshot from 2024-04-28 19-01-42.png")

Assembly:
![Assembled Hardware](https://foruda.gitee.com/images/1714302576306573846/73183db5_506465.png "Screenshot from 2024-04-28 19-07-26.png")

Instructions:
![Instructions](https://foruda.gitee.com/images/1714302832581754074/cdee9a2d_506465.png "Screenshot from 2024-04-28 19-13-32.png")

For time hardware synchronization: [https://zhuanlan.zhihu.com/p/646137909](https://zhuanlan.zhihu.com/p/646137909)
Alternative solutions: [https://www.jianshu.com/p/d4b5cf3c1475](https://www.jianshu.com/p/d4b5cf3c1475)
STM32 modifications: [https://bbs.huaweicloud.com/blogs/367173](https://bbs.huaweicloud.com/blogs/367173)

**Hardware Synchronization Connection Scheme:**
![Synchronization Scheme](https://foruda.gitee.com/images/1714007101841518195/55b5587b_506465.png "Screenshot")
Hardware synchronization principle:
![Synchronization Principle](https://foruda.gitee.com/images/1714007116511745374/ea46f4be_506465.png "Screenshot")

### STM32 Board Instructions:

![STM32 Instructions](https://foruda.gitee.com/images/1714304919558371005/81aecdff_506465.png "Screenshot from 2024-04-28 19-47-44.png")

![STM32 Board](https://foruda.gitee.com/images/1714305002402889548/f3f53cc2_506465.png "Screenshot from 2024-04-28 19-47-25.png")

STM32 TX (PA9) output:
(You can connect PA9 and Gnd to a TTL to USB board, plug it into a computer and use a serial assistant to verify if the data output is correct)
![STM32 TX Output](https://foruda.gitee.com/images/1714009524215203325/f0ccfe8a_506465.png "Screenshot")

Additionally, STM32 needs to be powered (5V or 3.3V, ensure the pins correspond correctly).

Supplement
GPRMC data standard format:

```
$GPRMC,014600.00,A,2237.496474,N,11356.089515,E,0.0,225.5,310518,2.3,W,A*23
```

Content description:
```
field 0: $GPRMC, format ID, indicating the recommended minimum specific GPS/TRANSIT data (RMC)
field 1: UTC time, format hhmmss.ssss, representing hours, minutes, seconds.milliseconds
field 2: Status A: positioning success V: positioning failure
field 3: Latitude ddmm.mmmmmm degree format (zero-padded if leading digits are missing)
field 4: Latitude N (North) S (South)
field 5: Longitude dddmm.mmmmmm degree format (zero-padded if leading digits are missing)
field 6: Longitude E (East) W (West)
field 7: Speed (also 1.852 km/h)
field 8: Course over ground, degrees (2D direction, equivalent to 2D compass)
field 9: UTC date DDMMYY day, month, year
field 10: Magnetic variation (000-180) degrees (zero-padded if leading digits are missing)
field 11: Magnetic variation direction E = East W = West
field 12: Mode, A = automatic, D = differential, E = estimated, N = invalid data (protocol 3.0 content)
field 13: Checksum
```

Note: In Fast-LIVO, the checksum here is fixed in STM32, and the checksum function is disabled in the Aiva camera driver (which can cause data corruption or jumping values). In this project, this data is directly transmitted to the Mid360 LiDAR, processed by the LiDAR firmware. We cannot modify the LiDAR firmware, so the checksum here must be restored as required.

Original LiDAR SDK driver:

![LiDAR SDK](https://foruda.gitee.com/images/1716427482412949035/f2a5c9f2_506465.png "Screenshot from 2024-05-23 09-24-11.png")

STM32 modifications:

```c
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
        TIM_ClearITPendingBit(TIM3, TIM_IT_Update);  
        LED1=!LED1;
        TIM2->CNT=TIM2->ARR/2;
        PCout(13)=0;
    }

    if(ss<59){
        ss++;
    } else {
        ss=0;
        if(mm<59){
            mm++;
        } else {
            mm=0;
            if(hh<23){
                hh++;
            } else {
                hh=0;
            }
        }
    }

    sprintf(value_2, "%s%02d%02d%02d%s", gprmcStr, hh, mm, ss, ".00,A,2237.496474,N,11356.089515,E,0.0,225.5,230520,2.3,W,A*");
    strcpy(value_1,value_2);
    chckNum = checkNum(value_1);
    sprintf(chckNumChar, "%02X", chckNum);
    printf("%s", value_2);
    printf("%s\n", chckNumChar);
}
```

### Mid360 Wiring

Mid360 wiring sequence:
(Interface type: M12)
![M12 Interface](https://foruda.gitee.com/images/1714007137893666303/499e5f24_506465.png "Screenshot")

Where:
- Pins 4, 5, 6, and 7 connect to the RJ45 port's TX+, TX-, RX+, and RX- for point cloud data transmission
- Pins 1 and 2 connect to the power supply positive and negative terminals (voltage range: 9~27V)
- Pin 10 connects to the STM32's PA9 pin to receive GPS time synchronization information
- Pin 8 connects to the STM32's PB5 pin to receive a 1HZ PWM signal

![Mid360 Wiring](https://foruda.gitee.com/images/1715072925554958841/fb209f25_506465.png "Screenshot from 2024-05-07 17-06-50.png")

The calibration origin of the Mid360 is at the top of the camera:
![Calibration Origin](https://foruda.gitee.com/images/1715073030653676617/24ec2ac4_506465.png "Screenshot from 2024-05-07 17-07-11.png")
![Mid360](https://foruda.gitee.com/images/1714007146054471299/04895f0d_506465.png "Screenshot")

The integrated navigation module only connects the GPRMC-Tx output pin to the LiDAR, while the PPS second pulse is provided by the microcontroller. The camera trigger pulse is also provided by the microcontroller's frequency divider. The absolute time of more than one second for the camera and LiDAR is provided by the integrated navigation (the LiDAR frame already has GNSS absolute time over one second), and the time below one second is aligned to the microcontroller's second pulse.

- Supports multiple cameras and multiple LiDARs, with adjustable camera frequency.
- Time synchronization precision is limited by the micro

controller's clock precision but is simple and effective for real-time operation.
- There is a power-up time error for the system since the microcontroller's second pulse starts at system power-up, causing a small power-up delay, unlike the integrated navigation's second pulse aligned with the atomic clock.
- There is an error with the integrated navigation GPRMC absolute time because the microcontroller's second pulse starts at power-up. However, if absolute time alignment is not required, it does not affect the operation.

This hardware time synchronization device can be optimized: receive GNSS signals or use an NTP server to align with absolute time, controlling the second pulse and camera trigger pulse in the absolute time domain.

![Time Synchronization](https://foruda.gitee.com/images/1714007479174371712/1b00ee30_506465.png "Screenshot")

Standard for successful synchronization, as shown below:
LivoxViewer display
![LivoxViewer Display](https://foruda.gitee.com/images/1716447552620545282/bf220451_506465.png "1716447533864.png")

### Camera Wiring

MV-CA013-21UC parameters:
![MV-CA013-21UC Parameters](https://foruda.gitee.com/images/1714305434783180073/785bed0b_506465.png "Screenshot from 2024-04-28 19-56-37.png")

Required cable:
Basler camera 6-pin trigger cable, mainly for obtaining the PWM signal externally to trigger the camera.
![Trigger Cable](https://foruda.gitee.com/images/1714305691985782521/7ded831d_506465.png "Screenshot from 2024-04-28 20-01-18.png")

Where:
- USB connects to the Jetson NX's USB 3.0 port (for data transmission and power supply)
- Pin 2 connects to the STM32's PA1 pin to receive an external 10HZ PWM signal

Pre-configure the camera using the MVS client to change the camera configuration to external hardware trigger mode.
Refer to the [camera user manual](https://www.hikrobotics.com/cn2/source/vision/document/2024/4/26/%E6%B5%B7%E5%BA%B7%E6%9C%BA%E5%99%A8%E4%BA%BAUSB3.0%E5%B7%A5%E4%B8%9A%E9%9D%A2%E9%98%B5%E7%9B%B8%E6%9C%BA%E7%94%A8%E6%88%B7%E6%89%8B%E5%86%8CV3.0.0_20231021_10427.pdf) for details.

Complete hardware wiring diagram:
![Complete Wiring](https://foruda.gitee.com/images/1714007324314286824/14984e5b_506465.jpeg "WeChat Image_20240425090814.jpg")

You can design your own mount or refer to the [official guide](https://github.com/sheng00125/LIV_handhold/tree/main).