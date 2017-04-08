## 1. iOS中的堆和栈
* 为什么OC对象需要进行内存管理，而其它非对象类型比如基本数据类型就不需要进行内存管理呢？  
因为Objective-C的对象在内存中是以堆的方式分配空间的,并且堆内存是由你释放的，就是release。  
OC对象存放于堆里面(堆内存要程序员手动回收)；非OC对象一般放在栈里面(栈内存会被系统自动回收)；堆里面的内存是动态分配的；所以也就需要程序员手动的去添加内存、回收内存。  

#### 总结区别
* 按管理方式分
  * 对于栈来讲，是由系统编译器自动管理，不需要程序员手动管理
  * 对于堆来讲，释放工作由程序员手动管理，不及时回收容易产生内存泄露
* 按分配方式分
  * 堆是动态分配和回收内存的，没有静态分配的堆
  * 栈有两种分配方式：静态分配和动态分配
    * 静态分配是系统编译器完成的，比如局部变量的分配
    * 动态分配是有alloc函数进行分配的，但是栈的动态分配和堆是不同的，它的动态分配也由系统编译器进行释放，不需要程序员手动管理  

#### 堆(heap)和栈(stack)的理解
  stack对象的优点主要有两点，一是创建速度快，二是管理简单，它有严格的生命周期。stack 对象的缺点是它不灵活。创建时长度是多大就一直是多 大，创建时是哪个函数创建的，它的owner 就一直是它。不像heap 对象那样有多个owner ，其实多个owner 等同于引用计数。只有 heap 对象才是采用“引用计数”方法管理它。    
  例如：  
``` objc  
/* NSString 的对象就是stack 中的对象，NSMutableString 的对象就是heap 中的对象。  
前者创建时分配的内存长度固定且不可修改；  
后者是分配内存长度是可变的，可有多个owner, 适用于计数管理内存管理模式。
*/
// 两类对象的创建方法也不同，前者直接创建 
NSString * str1=@"welcome";
// 而后者需要先分配再初始化
NSMutableString * mstr1=[[NSMutableString alloc] initWithString:@"welcome"]; 
```

## 2. iOS中的block  
  block本身是像对象一样可以retain，和release。但是，block在创建的时候，它的内存是分配在栈(stack)上，而不是在堆(heap)上。他本身的作于域是属于创建时候的作用域，一旦在创建时候的作用域外面调用block将导致程序崩溃。 使用retain也可以，但是block的retain行为默认是用copy的行为实现的， 因为block变量默认是声明为栈变量的，为了能够在block的声明域外使用，所以要把block拷贝（copy）到堆，所以说为了block属性声明和实际的操作一致，最好声明为copy。  
#### __block和__weak有什么区别？  
__block不管是ARC还是MRC模式下都可以使用，可以修饰对象，还可以修饰基本数据类型。  
__weak只能在ARC模式下使用，也只能修饰对象，不能修饰基本数据类型。  
__block对象可以在block中被重新赋值，__weak不可以。  
  
相比delegate的逻辑散落，blocks更加的优雅简洁，我对block比较深刻的体会就是它简化了回调的过程，可以让代码明显提高可读、可维护性和封装性。block的本质应该说是匿名函数，这是OC中所没有的，解决了方法不能传递问题。 

## 3. GCD线程队列
#### GCD API  
* _1. 系统标准提供的两个队列_
``` objc
// 全局队列，也是一个并行队列
dispatch_get_global_queue 
// 主队列，在主线程中运行，因为主线程只有一个，所以这是一个串行队列
dispatch_get_main_queue 
```
* _2. 除此之外，还可以自己生成队列_  
``` objc 
// 从DISPATCH_QUEUE_SERIAL看出，这是串行队列
dispatch_queue_create("com.demo.serialQueue", DISPATCH_QUEUE_SERIAL) 
// 同理，这是一个并行队列
dispatch_queue_create("com.demo.concurrentQueue", DISPATCH_QUEUE_CONCURRENT)
```   
  接下来是同步与异步线程的创建：
``` objc
dispatch_sync(..., ^(block)) // 同步线程
dispatch_async(..., ^(block)) // 异步线程
``` 

#### 同步与异步
串行与并行针对的是队列，而同步与异步，针对的则是线程。最大的区别在于，同步线程要阻塞当前线程，必须要等待同步线程中的任务执行完，返回以后，才能继续执行下一任务；而异步线程则是不用等待。  
 
