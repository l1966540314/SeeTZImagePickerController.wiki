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
参考简书：iOS触摸事件处理详解
https://www.jianshu.com/p/cb0314b72883
*/
```

