-----    
* Xcode 8 中提供了开发插件的扩展    
注释：
command+option + ／  
这个是查询系统方法属性和类等等：  command+ shift + o   
这个是选中当前一行：  control + shift + A  
这个是选中当前光标后的一行内容：  control + shift + E  
  
_common+shift+O 搜索文件 common+shift+J 定位到当前编辑的文件_
  
* 常见通知监听  
   一、键盘  
1、UIKeyboardWillShowNotification-将要弹出键盘  
2、UIKeyboardDidShowNotification-显示键盘  
3、UIKeyboardWillHideNotification-将要隐藏键盘  
4、UIKeyboardDidHideNotification-键盘已经隐藏  
5、UIKeyboardWillChangeFrameNotification-键盘将要改变frame  
6、UIKeyboardDidChangeFrameNotification-键盘已经改变frame  
  
   二、窗口  
1、UIWindowDidBecomeVisibleNotification-窗口可见  
2、UIWindowDidBecomeHiddenNotification-窗口隐藏  
3、UIWindowDidBecomeKeyNotification  
4、UIWindowDidResignKeyNotification  
  
   三、程序消息  
1、UIApplicationDidBecomeActiveNotification-程序从后台激活  
2、UIApplicationDidChangeStatusBarFrameNotification-状态栏frame改变  
3、UIApplicationDidChangeStatusBarOrientationNotification-状态栏方向改变  
4、UIApplicationDidEnterBackgroundNotification-进入后台  
5、UIApplicationDidFinishLaunchingNotification-程序加载完成  
6、UIApplicationDidReceiveMemoryWarningNotification-内存警告  
7、UIApplicationProtectedDataDidBecomeAvailable  
8、UIApplicationProtectedDataWillBecomeUnavailable  
9、UIApplicationSignificantTimeChangeNotification 重要的时间变化（新的一天开始或时区变化）  
10、UIApplicationWillChangeStatusBarOrientationNotification-将要改变状态栏方向  
11、UIApplicationWillChangeStatusBarFrameNotification-将要改变状态栏frame  
12、UIApplicationWillEnterForegroundNotification  
13、UIApplicationWillResignActiveNotification  
14、UIApplicationWillTerminateNotification  
  
   四、电池、方向、传感器  
1、UIDeviceBatteryLevelDidChangeNotification //电池电量  
2、UIDeviceBatteryStateDidChangeNotification //电池状态  
3、UIDeviceOrientationDidChangeNotification //方向  
4、UIDeviceProximityStateDidChangeNotification //近距离传感器  
  
   五、音视频  
1、MPMediaLibraryDidChangeNotification  
2、MPMusicPlayerControllerPlaybackStateDidChangeNotification  
3、MPMusicPlayerControllerNowPlayingItemDidChangeNotification  
4、MPMusicPlayerControllerVolumeDidChangeNotification  
  
   六、其他   
1、NSUserDefaultsDidChangeNotification 用户默认设置变化  
2、NSCurrentLocaleDidChangeNotification 本地化语言变化  
  
-----
* 触摸事件中的点  
translationInView： 该方法返回在横坐标上、纵坐标上拖动了多少像素  
translationInView：获取到的是手指移动后，在相对坐标中的偏移量  
locationInView:获取到的是手指点击屏幕实时的坐标点；   
velocityInView：在指定坐标系统中pan gesture拖动的速度  
  
-----  
* 修该iOS键盘上Return按钮的样式
设置为搜索，并且监听它被点击了，做出响应，先设置Return按键的样式，  
textField.returnKeyType = UIReturnKeySearch;//变为搜索按钮
textField.delegate = self;//设置代理
 
在代理方法中实现你想要的点击操作就可以了
```objc
- (BOOL)textFieldShouldReturn:(UITextField *)textField
{
    NSLog(@"点击了搜索");
    return YES;
}
```
这里有一些return按键的其他样式

typedef NS_ENUM(NSInteger, UIReturnKeyType) {

    UIReturnKeyDefault,

    UIReturnKeyGo,//去往

    UIReturnKeyGoogle,

    UIReturnKeyJoin,//加入

    UIReturnKeyNext,//下一步

    UIReturnKeyRoute,

    UIReturnKeySearch,//搜索

    UIReturnKeySend,//发送

    UIReturnKeyYahoo,

    UIReturnKeyDone,//完成

    UIReturnKeyEmergencyCall,

    UIReturnKeyContinue NS_ENUM_AVAILABLE_IOS(9_0),

};  
当然，要显示中文，还得设置info.plist中  
  
-----  
* ￼￼￼￼