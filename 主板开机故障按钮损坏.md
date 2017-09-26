# **Phenomenon**
按下电源键没反应，灯不亮，风扇不转
# **Theory**
## 认识主板

1. PCB（printed circuit board）印刷电路板
2. Chipset 芯片组厂商：VIA（威胜）、SIS（矽统）、Intel
3. NorthBridge & SouthBridge
北桥：CPU、内存、系统总线
南桥：接口
北大南小、北桥nearer、北桥有散热片
4.接口
IDESATA串口：光驱、硬盘
PCI：网卡声卡显卡，故障检测卡、硬盘保护卡
AT（12引脚）、ATX（20引脚）电源
5. ![时钟电路](leanote://file/getImage?fileId=59ca2047fd9f6e0706000001)
+ 晶振，银白色，有两个石英片组成，具有压电效应（压<<==>>电）
+ 时钟发生器
6. USB2.0引脚
 输入、输出、电源、接地
7. 供电
 电容：有十字的是刻有防爆槽的业态电容
 电感线圈
 场效应片
8. 面板接线
【图片】
Power SW (PSW)|电源信号按钮
---|---
Reset SW (RET)|复位信号按钮
Power LED (P.LED)|电源指示灯
HDD LED (H.LED)|硬盘指示灯
Speaker (SPK)|机箱内置喇叭



9. ctr+alt+del 热启动，区别于普通冷启动，不运行开机自检

## 判断主板质量
1. 供电电路，几相电源
2. 看有没有防爆槽，没有的是固态电容；固态电容成本高质量好
3. 主板布局是否合理，多而不乱；看包面漆质量
4. 第一引脚的设置是否符合工业标准
 - 把芯片缺口朝左，左下为第一引脚，逆时针
 - 看芯片上的标示（一般是小圆点处为第一引脚）
 - 看反面焊点，方形为第一引脚
# **Reason**
开机触发电路故障，不是控制电路故障
按钮损坏，弹性消失，发送不出出发电平，造成无法开机
# **Further Judgement**
用金属导体短接Power SW引脚，正常开机则判断为开机按钮故障
# **Solution**
1. 用金属导体短接Power SW引脚
2. 用导线引出Power SW引脚，并短接
3. made Reset SW replaces Power SW
# **Question**