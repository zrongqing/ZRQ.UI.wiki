# XAML

## XAML

**官方教程** ：[XAML 样式 - Windows apps | Microsoft Docs](https://docs.microsoft.com/zh-cn/windows/apps/design/style/xaml-styles)

### 如何使用多个资源文件

```xaml
<Window.Resources>
    <ResourceDictionary>
        <ResourceDictionary.MergedDictionaries>
            <ResourceDictionary Source="/Views/DefaultStyle.xaml" />
        </ResourceDictionary.MergedDictionaries>
    </ResourceDictionary>
</Window.Resources>
```

### 引用资源文件的方式

WPF引入了统一资源标识Uri(Unified Resource Identifier)来标识和访问资源。
其中较为常见的情况是用Uri加载图像。表达式的一般形式为：协议+授权+路径
协议：pack://
授权：有两种。一种用于访问编译时已经知道的文件，用application:///
一种用于访问编译时不知道、运行时才知道的文件，用siteoforigin:///

一般用逗号代替斜杠，也就是改写作application:,,,和pack:,,,
路径：分为绝对路径和相对路径。一般选用相对路径，普适性更强

下面，我们举一个简单的例子：
pack://application:,,,/images/my.jpg
当然，WPF默认Uri设置有pack://application:,,,，所以我们也可以直接将其写作：/images/my.jpg

用XAML引用资源：

```xaml
<Image Source="pack://application:,,,/images/my.jpg"/>
```

也可以这样

```xaml
<Image Source="/images/my.jpg"/>
```

**WPF调用资源图片**:

```xaml
 imagePath = "pack://application:,,,/Solution;component/Properties/../images/star/my.jpg";
 
imageBrush.ImageSource = new BitmapImage(new Uri(imagePath, UriKind.RelativeOrAbsolute));
```

**WPF引用外部项目资源的方法**:

WPF中如果你使用的资源文件不是本程序集的，是另外的程序集，就可以这样做：
1.引用要用的程序集，pack://application:,,,/程序集名称;component/路径 ，其中pack://application:,,,可以省略

```xaml
<Image Source="pack://application:,,,/Skin;component/image/you.png" />
```

```xaml
<Image Source="/Skin;component/image/you.png" />
```

### 如何调转到绑定的对象

```xaml
d:DataContext="{d:DesignInstance viewModel:NetHeightPaneViewlModel}"
```
