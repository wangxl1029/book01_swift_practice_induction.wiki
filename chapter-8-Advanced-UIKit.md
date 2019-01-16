**索引**

+ [My Overview](#my-overview)
+ [My Note](#my-note)

第8章 高级UI：UI Kit第二部分
=========================

[![FTEe9P.th.jpg](https://s2.ax1x.com/2019/01/04/FTEe9P.th.jpg)](https://imgchr.com/i/FTEe9P) [![FTEnc8.th.jpg](https://s2.ax1x.com/2019/01/04/FTEnc8.th.jpg)](https://imgchr.com/i/FTEnc8)

**原书章节目录**

* 第8章 高级UI：UI Kit第二部分
    + 8.1 日期选择器(UIDatePicker)
        - 8.1.1 控件介绍
        - 8.1.2 UIDatePicker时间日期显示**实例**
        - 8.1.3 UIDatePicker倒计时显示**实例**
    + 8.2 网页控件(UIWebView) ——P323
    	- 8.2.1 UIWebView控件详解 ——P323
    + 8.3
    + 8.4 表格(UITableView)——339
    	- 8.4.1 UITableView介绍 ——339
    	- 8.4.2 表格控件简单示例 ——P341
    	- 8.4.3
    + 8.5
    + 8.6 导航条(UINavigationBar)与导航条控制器(UINavigationController)
        - 8.6.1 导航介绍
        - 8.6.2 导航条[实例][8.6.2]
        - 8.6.3 使用segue图形化导航设计
    + 8.7
    + 8.8 标签条(UITabBar)与标签页控件器(UITabBarController) ——P408
        - 8.8.1 标签页介绍 ——P408
        - 8.8.2 使用storyboard设计标签 ——P408
        - 8.8.3 [代码][8.8.3]实现标签页  ——P410

[8.6.2]: https://github.com/wangxl1029/book01_swift_practice_induction/tree/f0c9549972b6dfbd7748a31c24b8c69d147d461d/NaviRootViewApp "8.6.2 导航条实例代码"

[8.8.3]: https://github.com/wangxl1029/book01_swift_practice_induction/tree/v0.1.0-w.1/TabbedApp2 "8.8.3 代码实现标签页 代码连接"

My Overview
-----------
此章是本书的学习重点。

### 代码汇总


My Note
-------
### 8.6 导航条(UINavigationBar)与导航条控制器(UINavigationController)



#### My trouble shooting

##### issue#1 optional string的打印警告

如下代码会出现编译警告，因为`self.title`是一个optional string。

```swift
import UIKit

class DetailViewController: UIViewController {
    @objc func btnCodeClicked(sender: AnyObject) {
        print("title: \(self.title)")
    }
}
```

如上，代码会造成如下编译警告，因为`self.title`是一个optional string。

> String interpolation produces a debug description for an optional value; did you mean to make this explicit?

该警告代码执行打印语句的输出结果如下。

> title: Optional("UILabel")

### 8.8 标签条(UITabBar)与标签页控件器(UITabBarController)


<html>
<b>书评：</b>
<p>
</html>



#### 8.8.1 标签页介绍

#### 8.8.2 使用storyboard设计标签


书评：干净的、用iOS wizard生成的tabbed app代码参考
[github/tabbedApp](https://github.com/wangxl1029/book01_swift_practice_induction/tree/v0.1.0-w.1/TabbedApp/TabbedApp)



#### 8.8.3

Outer Link
----------
爱信息图床：<https://tu.aixinxi.net/>

- \[mp4#01\]: <http://t1.aixinxi.net/o_1d1bi3t1jr7411vpvl96qd1fioa.mp4>
- \[mp4#02\]: <http://t1.aixinxi.net/o_1d16dmj611fi5qou1902m7bljoc.mp4>
- \[mp4#03\]: <http://t1.aixinxi.net/o_1d1bfv50vhl1m6ub15tp7mlff.mp4>
