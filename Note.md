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