## LxGridViewFlowLayout.m

### 技术
```objc
#define stringify   __STRING
@stringify(collectionView)
//定义字符串相当于@"collectionView"

_longPressGestureRecognizer.cancelsTouchesInView = NO;
/**
cancelsTouchesInView
设置成NO表示当前控件响应后会传播到其他控件上，默认为YES
保证CollectionCell能响应事件
参考简书：iOS触摸事件处理详解
https://www.jianshu.com/p/cb0314b72883
*/

//手势添加优先级
[gestureRecognizer requireGestureRecognizerToFail:_longPressGestureRecognizer];
/**
手势识别是具有互斥的原则的，比如单击和双击，如果它识别出一种手势，其后的手势将不被识别。所以对于关联手势，要做特殊处理以帮助程序甄别，应该把当前手势归结到哪一类手势里面。
比如，单击和双击并存时，如果不做处理，它就只能发送出单击的消息。为了能够识别出双击手势，就需要做一个特殊处理逻辑，即先判断手势是否是双击，在双击失效的情况下作为单击手势处理。使用
[A requireGestureRecognizerToFail：B]函数，它可以指定当A手势发生时，即便A已经滿足条件了，也不会立刻触发，会等到指定的手势B确定失败之后才触发。
*/
```

`- (NSArray *)layoutAttributesForElementsInRect:(CGRect)rect`
```objc
/**
作用:返回指定区域的cell布局对象
什么时候调用:指定新的区域的时候调用 
(<__kindof UICollectionViewLayoutAttributes *>   iOS9之后的泛型 )
- (nullable NSArray<__kindof UICollectionViewLayoutAttributes *> *)layoutAttributesForElementsInRect:(CGRect)rect
UICollectionViewLayoutAttributes：称它为collectionView中的item（包括cell和header、footer这些）的《结构信息》

了解UICollectionViewLayoutAttributes参考：
https://www.jianshu.com/p/f7864d8447fd
*/

NSArray * layoutAttributesForElementsInRect = [super layoutAttributesForElementsInRect:rect];
//截取到父类所返回的数组（里面放的是当前屏幕所能展示的item的结构信息）

if (layoutAttributes.representedElementCategory == UICollectionElementCategoryCell)
//如果当前的元素分类是一个cell

layoutAttributes.hidden
//决定Item是否在当前情况下显示
```

`-(UICollectionViewLayoutAttributes *)layoutAttributesForItemAtIndexPath:(NSIndexPath *)indexPath`
```objc
返回指定indexPath的item的布局信息。子类必须重载该方法,该方法只能为cell提供布局信息，不能为补充视图和装饰视图提供。
UICollectionViewLayout详情参考：
https://www.jianshu.com/p/52336aa9fc2b
https://blog.csdn.net/qq_30513483/article/details/51611653
```

UIGestureRecognizerDelegate
```objc
@protocol UIGestureRecognizerDelegate <NSObject>
@optional

//开始进行手势识别时调用的方法，返回NO则结束识别，不再触发手势，用处：可以在控件指定的位置使用手势识别
- (BOOL)gestureRecognizerShouldBegin:(UIGestureRecognizer *)gestureRecognizer;

//是否支持多手势触发，返回YES，则可以多个手势一起触发方法，返回NO则为互斥
是否允许多个手势识别器共同识别，一个控件的手势识别后是否阻断手势识别继续向下传播，默认返回NO；
如果为YES，响应者链上层对象触发手势识别后，如果下层对象也添加了手势并成功识别也会继续执行，否则上层对象识别后则不再继续传播
- (BOOL)gestureRecognizer:(UIGestureRecognizer *)gestureRecognizer shouldRecognizeSimultaneouslyWithGestureRecognizer:(UIGestureRecognizer *)otherGestureRecognizer;

// 这个方法返回YES，第一个手势和第二个互斥时，第一个会失效
- (BOOL)gestureRecognizer:(UIGestureRecognizer *)gestureRecognizer shouldRequireFailureOfGestureRecognizer:(UIGestureRecognizer *)otherGestureRecognizer NS_AVAILABLE_IOS(7_0);

//这个方法返回YES，第一个和第二个互斥时，第二个会失效
- (BOOL)gestureRecognizer:(UIGestureRecognizer *)gestureRecognizer shouldBeRequiredToFailByGestureRecognizer:(UIGestureRecognizer *)otherGestureRecognizer NS_AVAILABLE_IOS(7_0);

//手指触摸屏幕后回调的方法，返回NO则不再进行手势识别，方法触发等
此方法在window对象在有触摸事件发生时，调用gesture recognizer的touchesBegan:withEvent:方法之前调用，
如果返回NO,则gesture recognizer不会看到此触摸事件。(默认情况下为YES)
- (BOOL)gestureRecognizer:(UIGestureRecognizer *)gestureRecognizer shouldReceiveTouch:(UITouch *)touch;
@end

详情参考：
https://www.jianshu.com/p/4f83db7e3e31
```

UIGestureRecognizerState

```objc
typedef NS_ENUM(NSInteger, UIGestureRecognizerState) {//手势识别器状态(由UIGestureRecognizer识别器接收识别), 枚举类型
    UIGestureRecognizerStatePossible,   // 识别器还没有识别出它的手势(状态)(Possible)，但是可能计算触摸事件。这是默认状态
     
    UIGestureRecognizerStateBegan,      // 识别器已经接收识别为此手势(状态)的触摸(Began)。在下一轮run循环中，响应方法将会被调用。
    UIGestureRecognizerStateChanged,    // 识别器已经接收到触摸，并且识别为手势改变(Changed)。在下一轮run循环中，响应方法将会被调用。
    UIGestureRecognizerStateEnded,      // 识别器已经接收到触摸，并且识别为手势结束(Ended)。在下一轮run循环中，响应方法将会被调用并且识别器将会被重置到UIGestureRecognizerStatePossible状态。
    UIGestureRecognizerStateCancelled,  // 识别器已经接收到触摸，这种触摸导致手势取消(Cancelled)。在下一轮run循环中，响应方法将会被调用。识别器将会被重置到UIGestureRecognizerStatePossible状态。
     
    UIGestureRecognizerStateFailed,     // 识别器已经接收到一个触摸序列，不能识别为手势(Failed)。响应方法将不会被调用，并且识别器将会重置到UIGestureRecognizerStatePossible。
     
    // 离散手势 - 手势识别器识别一个离散事件，但是不会报告改变（例如，一个轻击）不会过度到Began和Changed状态，并且不会失败(fail)或者被取消(cancell)
    UIGestureRecognizerStateRecognized = UIGestureRecognizerStateEnded // 识别器接收触摸，并且识别为此手势。在下一轮run循环中，响应方法将会被调用，并且识别将会重置至UIGestureRecognizerStatePossible。
};
```

CADisplayLink

```objc
@property(nonatomic) NSInteger frameInterval
  API_DEPRECATED("preferredFramesPerSecond", ios(3.1, 10.0), 
                 watchos(2.0, 3.0), tvos(9.0, 10.0));

@property(nonatomic) NSInteger preferredFramesPerSecond
    API_AVAILABLE(ios(10.0), watchos(3.0), tvos(10.0));

//这个属性说明了间隔多少帧调用一次回调。默认是0，即每帧都调用回调，换句话说，就是一秒回调60次。如果这个属性值设为2，那么就是每两帧回调 一次，也就是每秒回调30次。

详情参考：https://www.jianshu.com/p/e8ce4c197ae2
```

CGRect方法介绍
```objc
//CGRectOffset对CGRect按照（dx,dy）进行平移
CGRect CGRectOffset(CGRect rect, CGFloat dx, CGFloat dy)

//CGRectInset对CGRect进行平移和缩放并返回一个CGRect类型的数据
//首先将 rect 的坐标（origin）按照(dx,dy) 进行平移，然后将 rect 的大小（size） 宽度缩小2倍的 dx，高度缩小2倍的 dy
CGRect CGRectInset(CGRect rect, CGFloat dx, CGFloat dy)

详情参考：https://www.jianshu.com/p/b309d8c4a612
```

获取一个UIView的快照
```objc

//这个方法制作了一个UIView的副本，如果我们希望视图在执行动画之前保存现在的外观
[view snapshotViewAfterScreenUpdates:NO];

//开启位图上下文
UIGraphicsBeginImageContextWithOptions(size, self.opaque, 0);
//获取当前位图
CGContextRef ctx = UIGraphicsGetCurrentContext();
//将视图渲染到位图上
[view.layer renderInContext:ctx];
//获取当前图片
UIImage *currentImage = UIGraphicsGetImageFromCurrentImageContext();
//结束位图编辑
UIGraphicsEndImageContext();

详情参考：https://www.jianshu.com/p/de257b5b5439
        https://www.jianshu.com/p/4e22c6ac114d
```

常规动画属性
```objc
UIViewAnimationOptionBeginFromCurrentState：所有视图从当前状态开始运行
UIViewAnimationOptionLayoutSubviews：动画过程中保证子视图跟随运动
UIViewAnimationOptionAllowUserInteraction：动画过程中允许用户交互
UIViewAnimationOptionRepeat：重复运行动画。
UIViewAnimationOptionAutoreverse ：动画运行到结束点后仍然以动画方式回到初始点。UIViewAnimationOptionOverrideInheritedDuration：忽略嵌套动画时间设置。
UIViewAnimationOptionOverrideInheritedCurve：忽略嵌套动画速度设置。
UIViewAnimationOptionAllowAnimatedContent：动画过程中重绘视图（注意仅仅适用于转场动画）。UIViewAnimationOptionShowHideTransitionViews：视图切换时直接隐藏旧视图、显示新视图，而不是将旧视图从父视图移除（仅仅适用于转场动画）
UIViewAnimationOptionOverrideInheritedOptions ：不继承父动画设置或动画类型。

UIViewAnimationOptionCurveEaseInOut：动画先缓慢，然后逐渐加速。
UIViewAnimationOptionCurveEaseIn ：动画逐渐变慢。
UIViewAnimationOptionCurveEaseOut：动画逐渐加速。
UIViewAnimationOptionCurveLinear ：动画匀速执行，默认值。

UIViewAnimationOptionTransitionNone：没有转场动画效果。
UIViewAnimationOptionTransitionFlipFromLeft ：从左侧翻转效果。
UIViewAnimationOptionTransitionFlipFromRight：从右侧翻转效果。
UIViewAnimationOptionTransitionCurlUp：向后翻页的动画过渡效果。
UIViewAnimationOptionTransitionCurlDown ：向前翻页的动画过渡效果。
UIViewAnimationOptionTransitionCrossDissolve：旧视图溶解消失显示下一个新视图的效果。UIViewAnimationOptionTransitionFlipFromTop ：从上方翻转效果。
UIViewAnimationOptionTransitionFlipFromBottom：从底部翻转效果。
```
`invalidateLayout`

collectionView能够直接使用自定义layout来布局. 当collectionView需要布局时(初次显示/resize), 会要求layout对象提供布局信息. 也可以通过调用invalidateLayout方法来显示地通知collectionView更新布局. 该方法会使collectionView丢弃现有的布局信息并让layout对象产生信息的布局信息提供给collectionView

注意:不要把layout的invalidateLayout方法和collectionView的reloadData方法弄混淆了. 调用invalidateLayout方法时, collectionView中的cell和view都不变, 变的是布局信息, 因为layout对象会重新计算一次所有item的layout attribute. 调用reloadData方法, 是因为DataSource中的数据有变化, collectionView的布局信息不会变

[iOS Collection View 编程指导(一)-Collection View基础](https://www.jianshu.com/p/dd265d430a93)

[iOS Collection View 编程指导(二)-DataSource和Delegate的设计](https://www.jianshu.com/p/266cbe3264a6)

[iOS Collection View 编程指导(三)-如何使用Flow Layout](https://www.jianshu.com/p/3d6a45d8c39c)

[iOS Collection View 编程指导(四)-添加手势](https://www.jianshu.com/p/7dbafd4a592d)

[iOS Collection View 编程指导(五)-创建自定义Layout](https://www.jianshu.com/p/9da26c82dcd3)

[iOS Collection View 编程指导(六)-一个自定义布局的列子](https://www.jianshu.com/p/18e9a656b4b3)