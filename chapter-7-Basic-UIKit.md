### 第7章 普通UI：

[![FTEm1f.th.jpg](https://s2.ax1x.com/2019/01/04/FTEm1f.th.jpg)](https://imgchr.com/i/FTEm1f) [![FTEe9P.th.jpg](https://s2.ax1x.com/2019/01/04/FTEe9P.th.jpg)](https://imgchr.com/i/FTEe9P)

#### 7.2 标签(UILabel)

##### 7.2.1 标签的创建

原书里的代码在新版iOS框架里已不可用了。

###### 原书内容

```swift
import UIKit

class ViewController: UIViewController {
    override func viewDidLoad() {
        super.viewDidLoad()
        var label = UILabel(frame: CGRectMake(10, 20, 300, 100))
        label.text = "Swift《语言视点入门》"
        self.view.addSubview(label)
    }
}
```

##### 7.2.2 背景颜色和文字颜色的设置


```swift
label.textColor = UIColor.white
label.backgroundColor = UIColor.black;
```
#### 7.4 文本框(UITextField)

先上新版iOS框架的示例代码
```swift
let textField = UITextField(frame: CGRect(x: 10, y: 190, width: 200, height: 30))
// 设置边框样式为圆角矩形
textField.borderStyle = UITextField.BorderStyle.roundedRect
textField.placeholder = "请输入用户名"
textField.text = "luofei614"
textField.clearButtonMode = UITextField.ViewMode.whileEditing
//textField.background = UIImage(cgImage: "background")

self.view.addSubview(textField)

```

##### 7.4.1 文本框的创建

##### 7.4.2 设置文本样式

##### 7.4.3 键盘设置

##### 7.4.4 清除按钮

属性clearButtonMode可以设置清除按按钮（输入框上的小叉）,
新版iOS框架的示例代码如下，其中注释为属性的说明。

```swift
let textField = UITextField(frame: CGRect(x: 10, y: 190, width: 200, height: 30))
// 表示编辑时出现清除按钮
textField.clearButtonMode = UITextField.ViewMode.whileEditing
// 表编辑时不出现清除按钮，编辑完后出现清除按钮
textField.clearButtonMode = UITextField.ViewMode.unlessEditing
// 表示一直显示清除按钮
textField.clearButtonMode = UITextField.ViewMode.always
```

书中使用老版的iOS框架的代码，例如：

```swift
textField.clearButtonMode = UITextFieldViewMode.whileEditing
```

从代码中可见，其实旧版代码只比新版代码少了个小点，
但不能在新版的iOS框架中使用了。

##### 7.4.5 背景设置

使用background属性可以设置输入框的背景图片，属性为UIImage类型。
老版代码如下，新版代码我没有尝试过。

```swift
textField.background = UIImage(name: "background")
```


