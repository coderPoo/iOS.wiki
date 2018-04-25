### NSTimLoopr循环引用，与runloop关系
NSTimer内存泄露是因为VC与timer循环引用吗？ NO NO NO  
  
    小伙伴们都知道，循环引用造成内存泄露，所谓循环引用就是强指针炼成一个环.   
    但是，没有连成环的强指针引用同样可能造成内存泄漏，如NSTimer  
注意：timer内存泄露，被认为是vc与timer循环引用造成的，这是错误的

## 正文
* 内存泄露
NSTimer内存泄露的坑很多人都遇见过，为了避免内存泄露，大部分人这么做   
```oc
- (void)dealloc {  
    [_timer invalidate];  
}
```
或者
```oc
- (void)dealloc {  
    [_timer invalidate];  
    _timer = nil;
}
```
***然而，并没有用***   
  
实例代码
```
@interface TimerViewController ()

@property(nonatomic,weak) NSTimer *timer;

@end

@implementation TimerViewController

- (void)viewDidLoad {
    [super viewDidLoad];
    // Do any additional setup after loading the view.
    
    TimerProxy *proxy = [TimerProxy proxyWithTarget:self];
    _timer = [NSTimer scheduledTimerWithTimeInterval:1.0 target:proxy selector:@selector(handleTimer:) userInfo:nil repeats:YES];
    
    [_timer fire];
}

- (void)dealloc {
    [_timer invalidate];
    _timer = nil;
}

- (void)handleTimer:(id)sender {
    NSLog(@"TimerViewController handle Timer");
}
```
   
这行代码
```
    _timer = [NSTimer scheduledTimerWithTimeInterval:1.0 target:proxy selector:@selector(handleTimer:) userInfo:nil repeats:YES];
```
这个timer会强引用target,即timer强引用vc,然而vc并没有强引用timer，哪来的vc与timer循环引用？但是，如果vc没有强引用timer，timer是如何存活的？  
  
其实，上局代码默认将timer加入到currentRunloop中，currentRunloop会强引用timer,而此时的currentRunloop就是mainRunLoop,mainRunLoop一直存活，所以timer一直被强引用着。  

 如，我们还会显式的这么写（这种runloop模式，在scrollview滑动时同样可以工作）：

```
- (void)viewDidLoad {
    [super viewDidLoad];
    // Do any additional setup after loading the view.
    
    _timer = [NSTimer scheduledTimerWithTimeInterval:1.0 target:proxy selector:@selector(handleTimer:) userInfo:nil repeats:YES];
    [[NSRunLoop currentRunLoop] addTimer:_timer forMode:NSRunLoopCommonModes];
    [_timer fire];
}
```
__回到问题，为啥vc的dealloc方法进不去？__

  
  
从以上关系图可见，只要runLoop存活，vc必然存活，所以vc的dealloc方法自然就不会执行。因此，将timer的销毁方法放在dealloc中必然造成内存泄漏！   
基于这种关系链，只要销毁两条线中的任意一条，就不会出现内存泄漏  
所以出现了这种方案：

```
- (void)viewWillDisappear:(BOOL)animated {
    [super viewWillDisappear:animated];
    [_timer0 invalidate];
}
```
这样做简单粗暴，直接将两条线都销毁，确实没有内存泄漏，可以满足部分场景。但是如果在这个vc基础上push一个新vc，而原vc的定时器还要继续工作，这种方案显然无法满足需求。

虽然NSRunLoop提供了addTimer接口，但是并没有提供removeTimer接口，显然，runLoop与timer这条线无法直接销毁，所以只能从vc与timer持有关系入手。
(CFRunLoopRef有这种接口)

```
CF_EXPORT void CFRunLoopAddTimer(CFRunLoopRef rl, CFRunLoopTimerRef timer, CFRunLoopMode mode);  
CF_EXPORT void CFRunLoopRemoveTimer(CFRunLoopRef rl, CFRunLoopTimerRef timer, CFRunLoopMode mode);

```
思路很简单，以NSProxy为基类，创建一个weak proxy类，弱引用target即可，关系图如下：

proxy弱引用vc，所以vc可以释放，当vc执行dealloc，在dealloc内部销毁timer即可

proxy可以这么写：

.h文件
```
#import <Foundation/Foundation.h>

@interface TimerProxy : NSProxy

@property(nonatomic,weak,readonly) id target;

+ (instancetype)proxyWithTarget:(id)target;

@end

```
.m文件
```
#import "TimerProxy.h"

@interface TimerProxy ()

@property(nonatomic,weak) id target;

@end


@implementation TimerProxy

- (instancetype)initWithTarget:(id)target {
    _target = target;
    return self;
}

+ (instancetype)proxyWithTarget:(id)target {
    return [[self alloc] initWithTarget:target];
}

- (NSMethodSignature *)methodSignatureForSelector:(SEL)sel {
    NSMethodSignature *signature = [_target methodSignatureForSelector:sel];
    return signature;
}

-(void)forwardInvocation:(NSInvocation *)invocation {
    if ([_target respondsToSelector:invocation.selector]) {
        [invocation invokeWithTarget:_target];
    }
}

- (NSUInteger)hash {
    return [_target hash];
}

- (Class)superclass {
    return [_target superclass];
}

- (BOOL)isKindOfClass:(Class)aClass {
    return [_target isKindOfClass:aClass];
}

-(BOOL)isMemberOfClass:(Class)aClass {
    return [_target isMemberOfClass:aClass];
}

- (BOOL)conformsToProtocol:(Protocol *)aProtocol {
    return [_target conformsToProtocol:aProtocol];
}

- (BOOL)isProxy {
    return YES;
}

- (NSString *)description {
    return [_target description];
}

- (NSString *)debugDescription {
    return [_target debugDescription];
}

@end

```
此时代码主要这样写就可以了
```
- (void)viewDidLoad {
    [super viewDidLoad];
    // Do any additional setup after loading the view.
    
    TimerProxy *proxy = [TimerProxy proxyWithTarget:self];
    _timer = [NSTimer scheduledTimerWithTimeInterval:1.0 target:proxy selector:@selector(handleTimer:) userInfo:nil repeats:YES];
    [[NSRunLoop currentRunLoop] addTimer:_timer forMode:NSRunLoopCommonModes];
    [_timer fire];
}

- (void)dealloc {
    [_timer invalidate];
    _timer = nil;
}
```

* 子线程中开启 NSTimer，以及NSTimer与NSRunLoop关系

如果子线程中


