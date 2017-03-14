### Core Animation:

1.1 基本布局动画[apple文档](https://developer.apple.com/library/content/documentation/WindowsViews/Conceptual/ViewPG_iPhoneOS/AnimatingViews/AnimatingViews.html#//apple_ref/doc/uid/TP40009503-CH6-SW1) 中的“Animations”部分


1.2 [apple文档 Basic Animations](https://developer.apple.com/library/content/documentation/Cocoa/Conceptual/Animation_Types_Timing/Articles/PropertyAnimations.html#//apple_ref/doc/uid/TP40006672-SW11) 
 关键帧动画CAKeyframeAnimation，之所以叫做关键帧动画是因为，这个类可以实现，某一属性按照一串的数值进行动画，就好像制作动画的时候一帧一帧的制作一样。一般使用的时候  首先通过 animationWithKeyPath 方法 创建一个CAKeyframeAnimation实例

1.3 关键帧动画的基础步骤
	a.决定你想要做动画的属性(例如,框架,背景,锚点,位置,边框,等等) 
	b.在动画对象值的区域中,指定开始,结束,和中间的值。这些都是你的关键帧(看清单 4-2)
	c.使用 duration 这个字段指定动画的时间
	d.通常来讲,通过使用 times 这个字段,来给每帧动画指定一个时间。如果你没有指定这些,核心动画就会通过你在 values 这个字段指定的值分割出时间段。
	e.通常,指定时间功能来控制步调。 这些都是你需要做的。你创建你的动画和增加他们到层中。调用-addAnimation 就开始了动画。 

1.4 
 UIView和CALayer的选择
	通过CALayer，就能做出跟UIImageView一样的界面效果。既然CALayer和UIView都能实现相同的显示效果，那究竟该选择谁好呢？
	其实，对比CALayer，UIView多了一个事件处理的功能。也就是说，CALayer不能处理用户的触摸事件，而UIView可以
所以，如果显示出来的东西需要跟用户进行交互的话，用UIView；如果不需要跟用户进行交互，用UIView或者CALayer都可以。当然，CALayer的性能会高一些，因为它少了事件处理的功能，更加轻量级。


1.5 核心动画中所有类都遵守CAMediaTiming协议。
CAAnaimation是个抽象类，不具备动画效果，必须用它的子类才有动画效果。

CAAnimationGroup和CATransition才有动画效果，CAAnimationGroup是个动画组，可以同时进行缩放，旋转（同时进行多个动画）。

CATransition是转场动画，界面之间跳转（切换）都可以用转场动画。

CAPropertyAnimation也是个抽象类，本身不具备动画效果，只有子类才有。

CABasicAnimation和CAKeyframeAnimation：
CABasicAnimation基本动画，做一些简单效果。
CAKeyframeAnimation帧动画，做一些连续的流畅的动画。

1.6 CAAnimation —— 是所有动画对象的父类，负责控制动画的持续时间和速度，是个抽象类，不能直接使用，应该使用它具体的子类。  
  
  
***

```objc
/*
 1. CATransform3D CATransform3DMakeTranslation (CGFloat tx, CGFloat ty, CGFloat tz) 的参数意思就是
 tx:：x平移。  ty：y平移。  tz：z平移

 2. CATransform3D CATransform3DMakeScale (CGFloat sx, CGFloat sy, CGFloat sz);
 
 sx：X轴缩放，代表一个缩放比例，一般都是 0 --- 1 之间的数字。
 
 sy：Y轴缩放。
 
 sz：整体比例变换时，也就是m11（sx）== m22（sy）时，若m33（sz）>1，图形整体缩小，若0<1，图形整体放大，若m33（sz）<0，发生关于原点的对称等比变换。

 3. CATransform3D CATransform3DMakeRotation (CGFloat angle, CGFloat x, CGFloat y, CGFloat z); 
 旋转效果。
 
 angle：旋转的弧度，所以要把角度转换成弧度：角度 * M_PI / 180。
 
 x：向X轴方向旋转。值范围-1 --- 1之间
 
 y：向Y轴方向旋转。值范围-1 --- 1之间
 
 z：向Z轴方向旋转。值范围-1 --- 1之间
 */
```
***  
 ```objc 
  //创建UIImageView  
  UIImageView *openningAnimation = [[UIImageView alloc] initWithFrame:CGRectMake(0,0,kUIScreen_Width,kUIScreen_Height)];  
    openningAnimation.image = [UIImage imageNamed:@"image_last.png"];  
   [self.view addSubview:openningAnimation];  
  
  //创建CAKeyframeAnimation  
  CAKeyframeAnimation *animation = [CAKeyframeAnimation animationWithKeyPath:@"contents"];  
   animation.duration = animationTime;  
   animation.delegate = self;   
  
  //存放图片的数组  
   NSMutableArray *array = [NSMutableArray array];  
   for(NSUInteger i = 0;i < count ;i++) {  
         
        UIImage *img = [UIImage imageNamed:[NSString stringWithFormat:"image_%d.png",i]];  
        CGImageRef cgimg = image.CGImage;  
        [array addObject:(__bridge UIImage *)cgimg];  
   }  
  
   animation.values = array;  
   [openningAnimation.layer addAnimation:animation forKey:nil]; 
```
***    
  
#### - iOS动画中的枚举UIViewAnimationOptions -
```objc
UIViewAnimationOptionLayoutSubviews //提交动画的时候布局子控件，表示子控件将和父控件一同动画。
UIViewAnimationOptionAllowUserInteraction //动画时允许用户交流，比如触摸
UIViewAnimationOptionBeginFromCurrentState //从当前状态开始动画
UIViewAnimationOptionRepeat //动画无限重复
UIViewAnimationOptionAutoreverse //执行动画回路,前提是设置动画无限重复
UIViewAnimationOptionOverrideInheritedDuration //忽略外层动画嵌套的执行时间
UIViewAnimationOptionOverrideInheritedCurve //忽略外层动画嵌套的时间变化曲线
UIViewAnimationOptionAllowAnimatedContent //通过改变属性和重绘实现动画效果，如果key没有提交动画将使用快照
UIViewAnimationOptionShowHideTransitionViews //用显隐的方式替代添加移除图层的动画效果
UIViewAnimationOptionOverrideInheritedOptions //忽略嵌套继承的选项
//时间函数曲线相关
UIViewAnimationOptionCurveEaseInOut //时间曲线函数，由慢到快
UIViewAnimationOptionCurveEaseIn //时间曲线函数，由慢到特别快
UIViewAnimationOptionCurveEaseOut //时间曲线函数，由快到慢
UIViewAnimationOptionCurveLinear //时间曲线函数，匀速
//转场动画相关的
UIViewAnimationOptionTransitionNone //无转场动画
UIViewAnimationOptionTransitionFlipFromLeft //转场从左翻转
UIViewAnimationOptionTransitionFlipFromRight //转场从右翻转
UIViewAnimationOptionTransitionCurlUp //上卷转场
UIViewAnimationOptionTransitionCurlDown //下卷转场
UIViewAnimationOptionTransitionCrossDissolve //转场交叉消失
UIViewAnimationOptionTransitionFlipFromTop //转场从上翻转
UIViewAnimationOptionTransitionFlipFromBottom //转场从下翻转
　补充：关于最后一组转场动画它一般是用在这个方法中的：
　　　　[UIView transitionFromView: toView: duration: options: completion:^(BOOL finished) {}];
　该方法效果是插入一面视图移除一面视图，期间可以使用一些转场动画效果。  
```

> ##### iOS usingSpringWithDamping动画   
```objc
// - usingSpringWithDamping的范围为0.0f到1.0f，数值越小「弹簧」的振动效果越明显
// - initialSpringVelocity表示初始的速度，数值越大一开始移动越快
[UIView animateWithDuration:duration
                          delay:0.0
         usingSpringWithDamping:0.6
          initialSpringVelocity:0.0
                        options:UIViewAnimationOptionCurveLinear
                     animations:^{
                     } completion:^(BOOL finished) {
                     }];   
``` 
 usingSpringWithDamping的UIView动画API是iOS7新加入的，描述了一个模拟弹簧动作的动画曲线，我们在这里只做使用，更多信息可以参看[相关文档]  
  
> ##### iOS transitionWithView动画   
```objc 
    // transition动画：指定一个view，单独为它设置transition的动画
    // option设置动画类型，这里使用翻页动画以及淡出淡入
    [UIView transitionWithView:button duration:0.7 options:UIViewAnimationOptionTransitionCurlDown | UIViewAnimationOptionCurveEaseOut animations:^{

    } completion:nil];
```    

(https://developer.apple.com/reference/uikit/uiview#//apple_ref/occ/clm/UIView/animateWithDuration:delay:usingSpringWithDamping:initialSpringVelocity:options:animations:completion:)；（顺便多说一句，iOS7中对UIView动画添加了一个很方便的Category，UIViewKeyframeAnimations。使用其中方法可以为UIView动画添加关键帧动画）   