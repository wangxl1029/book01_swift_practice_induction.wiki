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
    	- 8.2.2 UIWebView控件基本实例 ——P325
    	- 8.2.3 UIWebView浏览器实例 ——P328
    + 8.3 工具条(UIToolBar) ——P331
    	- 8.3.1 工具条控件介绍 ——331
    	- 8.3.2 工具条控件操作实例 ——332
    	- 8.3.3 自制小型浏览器 ——P333 [代码](http://)
    + 8.4 表格(UITableView)——339
    	- 8.4.1 UITableView介绍 ——339
    	- 8.4.2 表格控件简单示例 ——P341
    	- 8.4.3 表格控件属性详解 ——P344 [代码](http://)
        - 8.4.4 自定义单元格详解 ——P352 [代码](#)
    + 8.5 搜索条(UISearchBar)
    + 8.6 导航条(UINavigationBar)与导航条控制器(UINavigationController) ——P391
        - 8.6.1 导航介绍 ——P391
        - 8.6.2 导航条[实例][8.6.2] ——P391
        - 8.6.3 使用segue图形化导航设计  ——P398
    + 8.7 网格(UICollectionView)与风格控制器 ——P400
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
	- **8.6.2 导航条**演示：进入detail view的页面迁移出现卡顿现象。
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
		* 平坦(plain)表格和分组(grouped)表格。
	- Commit ID: **b8ebf7**de04123b5bc5ea28cd17d500f091c3700a
	- 实验设备：iPhone SE模拟器。
+ \[mp4#04\]: <http://t1.aixinxi.net/o_1d1d07kguqvvoih841j7eck5a.mp4>
	- **8.4.4 自定义单元格详解**演示：展示了单元格的value1和value2的style。
	- Commit ID: **6f75e6**e1288d0c4f10ff9a726681d27250e31391
	- 实验设备：iPhone SE模拟器。

### 实验路线

思路是先找到一个可以像定制应用程序菜单一样制定功能入口的一个iOS的UI方案。预想的方案有
- 方案⑴ 标签条/标签页方案
- 方案⑵ 导航条/导航控制器方案
- 方案⑶ 主从(master/detail)视图方案

其中，方案⑵和方案⑶本质是一回事儿。然后，把具体简单的UIKit控件放到标签页或从视图里，
这样可以把书中代码尽量合到少数工程里去。先从方案⑴入手的实验路线如下表：

步骤号 | 步骤 | 对应章节
------|-----|--------
step1 | tabbed app2 | 8.8.3 代码实现标签页
step2 | master/detail app | 8.6.3 使用segue图形化导航设计
step3 | tabbed app | 8.8.2 使用storyboard设计标签
step4 | navigation app | 8.6.2 导航条实例
step5 | table view | 8.4.2 表格控件简单示例
(ditto) | (ditto) | 8.4.3 表格控件属性详解
(ditto) | (ditto) | 8.4.4 自定义单元格详解

#### Step1 tabbed app2

即，在Xcode中的app工程名为TabbedApp2。参考下表，

branch | commit ID | implement
-------|-----------|----------
master | [**9957c1**][9957c1]c963b8764d4af599d41cc0e5b87f77dded | initial project
master | [**842ea8**][842ea8]b7d8b72498b0d2e349334ebb6adcabdb87 | coding done

[9957c1]:https://github.com/wangxl1029/book01_swift_practice_induction/commit/9957c1c963b8764d4af599d41cc0e5b87f77dded "github:commit 9957c1的版本差分"
[842ea8]:https://github.com/wangxl1029/book01_swift_practice_induction/commit/842ea8b7d8b72498b0d2e349334ebb6adcabdb87 "github:commit 842ea8的版本差分"

其中，
- 代码**9957c1**是一个空的single view app工程。
- 代码**842ea8**在代码**9957c1**基础上添加了**8.8.3小节**的完整代码。
   * 代码实现了"公开课", "全栈课", "设置"三个标签的tabbed bar。
   * 每个标签页别显示"公开课", "全栈课", "设置"的label。



#### Step2 master/detail app

用iOS app面板上选的主从视图app生成的初始app工程，主视图上列表选项是空的，要用手工添加新选项，
或手工删除旧选项。新增的选项用时间命名的，点击进入从视图会在视图中央显示这个时间的label。


branch | commit ID | implement
-------|-----------|----------
master | db7c3eecace68c3712d2bceade7fa79ff509e609 | initial project


#### Step3 tabbed app

主从视图里的主视图功能表由用户手动增减，与期待的可定制设想不符，转向尝试用wizard生成可定制的tabbed app。
StoryBoard生成第三tab和tabbed view，实现预期的定制要求。

branch | commit ID | implement
-------|-----------|----------
master | 2380421360cbf9562b9c41f794f7ac24efb7ff62 | initial project
dev | 324323303cd218f2b5b3393c198e624a720e49f8 | add the 3rd view


#### Step4 navigation app


branch | commit ID | implement
-------|-----------|----------
dev | [fc5c8c][fc5c8c]be83f4c11174bf01514feaa15d38acde55 | initial project
dev | [00fec1][00fec1]baa74e0ac6e91395cabfc569b9051621d4 | add nav controller
dev | [48cce3][48cce3]b20434d7e58d2169fe351c863e6f59daff | the class of detail view
dev | [b56b04][b56b04]af77512f57f65b34279183bcff06e7b949 | add the code button
dev | [9e0ab0][9e0ab0]3747cdeecdbf217c2cb7e1fd3236d78da3 | clear control func
dev | [5cc9a6][5cc9a6]2889b28a2c5ff116c187de44eccdb6eff0 | load code func
dev | [**d4a5d4**][d4a5d4]4f35fee309f3faf471af7d0b09f7b838ec | code all done

[fc5c8c]:https://github.com/wangxl1029/book01_swift_practice_induction/commit/fc5c8cbe83f4c11174bf01514feaa15d38acde55 "版本差分"
[00fec1]:https://github.com/wangxl1029/book01_swift_practice_induction/commit/00fec1baa74e0ac6e91395cabfc569b9051621d4 "版本差分"
[48cce3]:https://github.com/wangxl1029/book01_swift_practice_induction/commit/48cce3b20434d7e58d2169fe351c863e6f59daff "版本差分"
[b56b04]:https://github.com/wangxl1029/book01_swift_practice_induction/commit/b56b04af77512f57f65b34279183bcff06e7b949 "版本差分"
[9e0ab0]:https://github.com/wangxl1029/book01_swift_practice_induction/commit/9e0ab03747cdeecdbf217c2cb7e1fd3236d78da3 "版本差分"
[5cc9a6]:https://github.com/wangxl1029/book01_swift_practice_induction/commit/5cc9a62889b28a2c5ff116c187de44eccdb6eff0 "版本差分"
[d4a5d4]:https://github.com/wangxl1029/book01_swift_practice_induction/commit/d4a5d44f35fee309f3faf471af7d0b09f7b838ec "版本差分"

#### Step5 table view

branch | commit ID | implement
-------|-----------|----------
dev | [4a9bea][4a9bea]690ba98e4ed007d6b4766cba42eda63007 | 3rd view controller
dev | [**4d7dc9**][4d7dc9]2a5749290b980787ab354025316cf442f2 | 8.4.2 all codes done
dev | [8281aa][8281aa]190c9226239796a1b9e7d09c81b394ee3e | add bar item button
dev | [**2292f4**][2292f4]4ffe46eaa1e199e8143e48c8be232b5423 | 8.4.3 all codes done
dev | [a7a330][a7a330]912733b03c1da82f6673a15f6844eac2e8 | remove margin overhead
dev | [b8ebf7][b8ebf7]de04123b5bc5ea28cd17d500f091c3700a | heart and detail
dev | [654bad][654bad]6b99903c5b0c40b13117b1ca4d99625cba | subtitle, value1/2
dev | [6f75e6][6f75e6]e1288d0c4f10ff9a726681d27250e31391 | unify group clicked func
dev | [**924130**][924130]75bb5a27239628d9904d748ccb08ca2d38 | 8.4.4 all codes done

[4a9bea]:https://github.com/wangxl1029/book01_swift_practice_induction/commit/4a9bea690ba98e4ed007d6b4766cba42eda63007 "版本差分"
[4d7dc9]:https://github.com/wangxl1029/book01_swift_practice_induction/commit/4d7dc92a5749290b980787ab354025316cf442f2 "版本差分"
[8281aa]:https://github.com/wangxl1029/book01_swift_practice_induction/commit/8281aa190c9226239796a1b9e7d09c81b394ee3e "版本差分"
[2292f4]:https://github.com/wangxl1029/book01_swift_practice_induction/commit/2292f44ffe46eaa1e199e8143e48c8be232b5423 "版本差分"
[a7a330]:https://github.com/wangxl1029/book01_swift_practice_induction/commit/a7a330912733b03c1da82f6673a15f6844eac2e8 "版本差分"
[b8ebf7]:https://github.com/wangxl1029/book01_swift_practice_induction/commit/b8ebf7de04123b5bc5ea28cd17d500f091c3700a "版本差分"
[654bad]:https://github.com/wangxl1029/book01_swift_practice_induction/commit/654bad6b99903c5b0c40b13117b1ca4d99625cba "版本差分"
[6f75e6]:https://github.com/wangxl1029/book01_swift_practice_induction/commit/6f75e6e1288d0c4f10ff9a726681d27250e31391 "版本差分"
[924130]:https://github.com/wangxl1029/book01_swift_practice_induction/commit/92413075bb5a27239628d9904d748ccb08ca2d38 "版本差分"



##### 自定义消息表

- 寄主项目：tabbed app
- 寄主页面：second view

### 小贴士

1. 制作plist文件。
2. 添加图片到Xcode asset。

My Note
-------

### 8.4 表格(UITableView)

### 8.4.1 UITableView

### 8.4.2 表格控件简单示例

#### 8.4.3 表格控件属性详解


:link:[视频演示][o_1d1bfv]

[o_1d1bfv]: http://t1.aixinxi.net/o_1d1bfv50vhl1m6ub15tp7mlff.mp4

##### 代码汇总

+ 代码1：a7a330912733b03c1da82f6673a15f6844eac2e8
	- **New feature**: tabbed app, 
		* 1) 删除first view里的原有的全部控件（两个label），添加一个tool bar和它上面的两个button item。
		* 2) 按工具栏上的plain button，以plain style显示控件表。按grouped button，以grouped style显示控件表。
+ 代码2：2292f44ffe46eaa1e199e8143e48c8be232b5423
	- **Code example**: 8.4.3小节完整代码。补全clicked函数注释和copy did receive memory warning函数。




#### 8.4.4 自定义单元格详解



这个小节的代码分为以下3块：

- 代码[**b8ebf7**][b8ebf7]：原书P353,P354，表项头添加:heart:形的图片icon。:link:[视频演示][o_1d1d07]
- 代码[**6f75e6**][6f75e6]：表项添加subtitle，并演示了以value1、value2的方式显示subtitle。:link:[视频演示][o_1d1d07]
- 代码[**924130**][924130]：原书P356~P369，完全自定义全新表项。表项效果为气泡消息，即，:speech_balloon:的样式。:link:[图片演示][o_1d1j8g]

[o_1d1d07]: http://t1.aixinxi.net/o_1d1d07kguqvvoih841j7eck5a.mp4 "表项头带心形图标和subtitle等效果"

[o_1d1j8g]:http://t1.aixinxi.net/o_1d1j8gnk0mtv83u2vno1p8voa.png-j.jpg

##### 代码 b8ebf7

在原书P354，有如下的特别说明。

> 可以看到，在普通控件的分组上，我们增加了一个心形图片，而在高级控件分组上，我们显示出了详细的说明。
> 为什么需要单独生成`UITableCell`呢？这就要从`UITableViewCell.CellStyle`说起。
> 默认的`UITableViewCell.CellStyle`是`UITableViewCell.CellStyle.default`，
> 没有详情标签，如果这个时候直接改的内容。会出现"fatal error: Can't unwap Optional.None"错误。
> 所以我们要重新初始化`UITableViewCell`，修改`UITableViewCell.CellStyle`为其它的值，
> 这里我们写成`UITableViewCell.CellStyle.subtitle`。

##### 代码 6f75e6

这段代码是我的个人实验，原书上是没有这段代码的。这段代码借用了tabbed app的second view。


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



#### 8.8.3 代码实现标签页
