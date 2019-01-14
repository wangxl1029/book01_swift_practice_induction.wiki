### 第8章 高级UI：UI Kit第二部分


[![FTEe9P.th.jpg](https://s2.ax1x.com/2019/01/04/FTEe9P.th.jpg)](https://imgchr.com/i/FTEe9P) [![FTEnc8.th.jpg](https://s2.ax1x.com/2019/01/04/FTEnc8.th.jpg)](https://imgchr.com/i/FTEnc8)

#### 8.6 导航条(UINavigationBar)与导航条控制器(UINavigationController)

P391


##### trouble shooting


```
import UIKit

class DetailViewController: UIViewController {
    @objc func btnCodeClicked(sender: AnyObject) {
        print("title: \(self.title)")
    }
}
```


> String interpolation produces a debug description for an optional value; did you mean to make this explicit?

> title: Optional("UILabel")

#### 8.8 标签条(UITabBar)与标签页控件器(UITabBarController)


<html>
<b>书评：</b>
<p>
</html>



##### 8.8.1 标签页介绍

##### 8.8.2 使用storyboard设计标签


书评：干净的、用iOS wizard生成的tabbed app代码参考
[github/tabbedApp](https://github.com/wangxl1029/book01_swift_practice_induction/tree/v0.1.0-w.1/TabbedApp/TabbedApp)



##### 8.8.3


