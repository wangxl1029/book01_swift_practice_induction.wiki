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
        - 8.4.4 自定义单元格详解 ——P352
        	* 代码1:
        	* 代码2:
        	* 代码3：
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

+ 标签页(tabbed view)标签条(tabbed bar)：二者结合通常是app的root视图组织形式。
+ 导航条(navigation bar)和导航控制器(navigation controller)：通常是嵌入在标签页里有若干选项，点击选项可进入具体的子页面。主要用在手机上。
+ 表格：这个用处最多，以下是几个典型的应用场景。
	- 用导于导航页面的选项。
	- 用于详细页面的结果列表。
	- 还可以定制成为气泡式的聊天窗口。

### 视频演示

以下demo视频托管在[爱信息图床](https://tu.aixinxi.net/)：<https://tu.aixinxi.net/>

+ \[mp4#01\]: <http://t1.aixinxi.net/o_1d1bi3t1jr7411vpvl96qd1fioa.mp4>
	- **8.6.2 导航条**演示：进入detail view的页面迁移出现++卡顿现象++。
	- Commit ID: **48cce3**b20434d7e58d2169fe351c863e6f59daff
	- 实验设备：iPhone SE真机。
+ \[mp4#02\]: <http://t1.aixinxi.net/o_1d16dmj611fi5qou1902m7bljoc.mp4>
	- **8.6.2 导航条**演示：设置了background color后，进入detail view的页面迁移卡顿现象消失。
		* Master view: 由UITableView实现。
		* Detail view: 此视图里没有添加任何控件，但在它的navigation bar上添加了右侧的代码Button。
	- Commit ID: **b56b04**af77512f57f65b34279183bcff06e7b949
	- 实验设备：iPhone SE模拟器。
+ \[mp4#03\]: <http://t1.aixinxi.net/o_1d1bfv50vhl1m6ub15tp7mlff.mp4>
	- **8.4.4 自定义单元格详解**演示：借用标签页展示了，
		* 单元格开头添加心形图片。
		* ++平坦(plain)++表格和++分组(grouped)++表格。
	- Commit ID: **b8ebf7**de04123b5bc5ea28cd17d500f091c3700a
	- 实验设备：iPhone SE模拟器。
+ \[mp4#04\]: <http://t1.aixinxi.net/o_1d1d07kguqvvoih841j7eck5a.mp4>
	- **8.4.4 自定义单元格详解**演示：展示了单元格的value1和value2的style。
	- Commit ID: **6f75e6**e1288d0c4f10ff9a726681d27250e31391
	- 实验设备：iPhone SE模拟器。

### 小贴士

1. 制作plist文件。
2. 添加图片到Xcode asset。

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

#### 8.4.4 自定义单元格详解

##### 代码汇总

+ **代码1**：**a7a330**912733b03c1da82f6673a15f6844eac2e8
	- **Refactor**: 去掉the first view工具栏顶部的空白，让界面效果更佳。
+ **代码2**：**b8ebf7**de04123b5bc5ea28cd17d500f091c3700a
	- **Refactor**: 小节8.4.4【自定义单元格详解】里的上一节代码改造代码，即，普通控件添加心形图标和高级控件添加detail text。
+ **代码3**：**654bad**6b99903c5b0c40b13117b1ca4d99625cba
	- **New feature**: demo the value1 and value2 cell style of UITableView on the section 8.4.4.
+ **代码4**：**6f75e6**e1288d0c4f10ff9a726681d27250e31391
	- **Refactor**: 8.4.4小节 合并grouped, value1, value2的action方法。




