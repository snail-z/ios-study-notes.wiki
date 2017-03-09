### 增加一个子视图控制器到你的容器里

为了能够通过代码将子视图控制器添加到容器类视图控制器中，如下步骤可以创建父子关系：  
> 
1.调用容器视图控制器 addChildViewController: 的方法，这个方法用来告诉UIKit你的容器类视图控制器即将要管理一个子视图控制器。  
2.增加子视图控制器的view到 容器视图控制的view（或者Container View）的视图层级结构中，千万别忘记设置大小的位置。  
3.为管理子视图控制的view的大小和位置添加约束条件。  
4.调用子视图控制的 didMoveToParentViewController: 方法。  
  
```objc 
- (void) displayContentController: (UIViewController*) content {
   [self addChildViewController:content];
   content.view.frame = [self frameForContentController];
   [self.view addSubview:self.currentClientView];
   [content didMoveToParentViewController:self];
}
// 在增加完之后，容器类视图控制器调用didMoveToParentViewController:方法，这是因为要给子视图控制器能够响应变化的机会。（调用相应的生命周期函数布局根视图）
```  
  
### 移除一个子视图控制器  
为了移除一个子视图控制器，移除父子关系必须遵循以下步骤：  
>   
1.调用子视图的 willMoveToParentViewController: 方法 参数为nil  
2.移除任何你对子视图控制的view的约束条件  
3.将子视图控制的view从容器类视图控制器的层级结构中移除  
4.调用子视图控制器的 removeFromParentViewController 方法 从而最终结束父子关系  

```objc  
- (void) hideContentController: (UIViewController*) content {
   [content willMoveToParentViewController:nil];
   [content.view removeFromSuperview];
   [content removeFromParentViewController];
}
```  
  
#####_! 注意点_
在调用`[父视图控制器 addChildViewController:子视图控制器]`之前，无需显式调用`[子视图控制器 willMoveToParentViewController:父视图控制器]`方法，因为已经默认调用了。  
在调用`[父视图控制器 addChildViewController:子视图控制器]`之后，要仅接着调用`[子视图控制器 didMoveToParentViewController:父视图控制器]`方法。  
在调用`[子视图控制器 removeFromParentViewController]`之前，必须先调用`[子视图控制器 willMoveToParentViewController:nil]`。  
在调用`[子视图控制器 removeFromParentViewController]`之后，无需显式调用`[子视图控制器didMoveToParentViewController:父视图控制器]`，因为已经默认调用了。  
在调用`transitionFromViewController`之前，调用`[fromController willMoveToParentViewController:nil]`。  
在调用`transitionFromViewController`之后，调用`[toController didMoveToParentViewController:父视图控制器]`。  

  
