##### BlueTooth：  
流程：建立中心角色—扫描外设（discover）—连接外设(connect)—扫描外设中的服务和特征(discover)—与外设做数据交互(explore and interact)—断开连接(disconnect)。
  
##### 细节：  
1. 设置过滤条件  
2. 扫描蓝牙外设列表  
3. 自定义服务  
4. 发现Services和搜索到的Characteristics  
5. 读写数据（数据交互是双向的，central《－》peripheral）  
6. 是以二进制流的方式发送的，是NSData的形式封装的。硬件数据格式的定义，以及数据接收的解析，数据的拆包处理，包序号  
7. App进入后台，防止通讯断开的操作，需设置Required background modes：App communicates using CoreBluetooth与App shares data using CoreBluetooth  
8. 距离可用信号强度 RSSI 来判断
  
  
##### 问题：
* 当中心设备周围统一的peripheral很多时，会出现连接、数据交互错误的问题，需要避免。必要时可根据获取外设的RSSI值来连接自己的设备
* 蓝牙4.0的交互不稳定，连接多次后可能还会随时断开，广播包中断，远程连接可能需要回连的时间也会较长
* BLE的连接成功后并没有真正绑定设备，绑定操作是在可读写数据后，App中也可模仿手机蓝牙设置，做绑定UUID操作，方便外设的直接连接
* IPhone4设备或者iOS8.0系统以下的设备，BLE交互不稳定，可能会出现连接不成功或搜索不到相应BLE设备等问题
* 标准服务不用配对，系统弹出配对提示只是自定义服务的结果

##### 应用：
* 蓝牙4.0的应用一般有手环，监测心率设备，支持BLE蓝牙耳机,控制LED灯的显示, 智能家居的使用，室内定位技术，穿戴式设备，  
* 小众应用或者游戏，其本质是一个小型封闭的局域网，不用经过第三方的Server或者Cloud，很安全。
 * a. 比如两台iPhone设备之间通过基于蓝牙的IM App进行聊天（距离这么近，为什么不当面聊，黑人问号？）
 * b. 比如一些基于蓝牙对战的小游戏。 
 * c. 比如通过蓝牙在iPhone和Macbook之间做数据同步。

======
参考：  
iOS开发之玩转蓝牙CoreBluetooth[http://mrpeak.cn/blog/ios-bluetooth/]  
『CoreBluetooth』－专业做蓝牙开发，谈及很多细节问题［http://www.saitjr.com/ios/core-bluetooth-read-write-as-central-role-best-practices.html］   
iOS-Bluetooth-MFI&BLE［http://www.itdadao.com/articles/c15a396414p0.html］    
手环蓝牙对接[http://www.jianshu.com/p/ee4fef3762ef]  
蓝牙相关流程[http://www.it610.com/article/3658778.htm]  

======