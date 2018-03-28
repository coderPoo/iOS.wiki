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






