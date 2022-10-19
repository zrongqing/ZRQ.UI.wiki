# C#-WPF

[TOC]

## ComboBox控件

### Question

#### ComboBox高度不对

如果ComboBox的高度不对，出现文字中偏高，或者中偏低的情况，请检查xaml样式的sytle样式，是否存在以下情况。

```xaml
<!--TextBlock-->
<Style TargetType="{x:Type TextBlock}">
    <Setter Property="VerticalAlignment" Value="Center"></Setter>
    <Setter Property="Height" Value="25"></Setter>
</Style>
```

主要是问题ComBox是一种复合控件，里面内置了 TextBlock，如果此时这么写，会造成Combox内置的TextBlock的属性也被更改，导致高度不对。

#### ComboBox绑定的是类，但是又不想重写 ToString() 怎么处理？

重写ComboBox的ItemTemplate

```xaml
<ComboBox.ItemTemplate>
    <DataTemplate>
        <TextBlock d:DataContext="{d:DesignInstance db:HWFillPattern}"
                   HorizontalAlignment="Stretch"
                   VerticalAlignment="Center"
                   Text="{Binding Path=Name}" />
    </DataTemplate>
</ComboBox.ItemTemplate>
```

## DataGrid控件

**官方文档**:

[DataGrid 类 (System.Windows.Controls) | Microsoft Docs](https://docs.microsoft.com/zh-cn/dotnet/api/system.windows.controls.datagrid?view=windowsdesktop-6.0)

### **表头居中**

```xaml
  <Window.Resources>
        <ResourceDictionary>
            <Style x:Key="dgHeader" TargetType="DataGridColumnHeader">
                <Setter Property="VerticalContentAlignment"  Value="Center"/>
                <Setter Property="HorizontalContentAlignment" Value="Center"/>
            </Style>
        </ResourceDictionary>
  </Window.Resources>
```

[WPF 4 DataGrid 控件（基本功能篇） - Gnie - 博客园 (cnblogs.com)](https://www.cnblogs.com/gnielee/archive/2010/04/16/wpf4-datagrid-control-basic.html)

[types - WPF DataGrid: Selecting CellTemplate by DataType of ItemsSoure - Stack Overflow](https://stackoverflow.com/questions/43248202/wpf-datagrid-selecting-celltemplate-by-datatype-of-itemssoure)

### 进入编辑前的判断

**事件**：

```c#
public event EventHandler<DataGridBeginningEditEventArgs> BeginningEdit;
```

能够在进入编辑事件前，触发

### 如何让某列的数据可以进入编辑或不进入编辑

**结合事件 BeginningEdit**：

在事件提供的参数中有 **DataGridBeginningEditEventArgs**，

```c#
public class DataGridBeginningEditEventArgs : EventArgs
{
    public DataGridBeginningEditEventArgs(DataGridColumn column, DataGridRow row, RoutedEventArgs editingEventArgs);

    public bool Cancel { get; set; }
    public DataGridColumn Column { get; }
    public DataGridRow Row { get; }
    public RoutedEventArgs EditingEventArgs { get; }
}
```

里面包含行列的信息，通过判断 **Colum** 的列名就可以判断

### 获取 DataGridRow DataGridCell

```c#
using System.Windows.Controls;
using System.Windows.Controls.Primitives;
using System.Windows.Media;

namespace Splash.WPF
{
    public static class DataGridPlus
    {
        /// <summary>
        /// 获取DataGrid控件单元格
        /// </summary>
        /// <param name="dataGrid">DataGrid控件</param>
        /// <param name="rowIndex">单元格所在的行号</param>
        /// <param name="columnIndex">单元格所在的列号</param>
        /// <returns>指定的单元格</returns>
        public static DataGridCell GetCell(this DataGrid dataGrid, int rowIndex, int columnIndex)        
        {
            DataGridRow rowContainer = dataGrid.GetRow(rowIndex);
            if (rowContainer != null)
            {
                DataGridCellsPresenter presenter = GetVisualChild<DataGridCellsPresenter>(rowContainer);
                DataGridCell cell = (DataGridCell)presenter.ItemContainerGenerator.ContainerFromIndex(columnIndex);
                if (cell == null)
                {
                    dataGrid.ScrollIntoView(rowContainer, dataGrid.Columns[columnIndex]);
                    cell = (DataGridCell)presenter.ItemContainerGenerator.ContainerFromIndex(columnIndex);
                }
                return cell;
            }
            return null;
        }

        /// <summary>
        /// 获取DataGrid的行
        /// </summary>
        /// <param name="dataGrid">DataGrid控件</param>
        /// <param name="rowIndex">DataGrid行号</param>
        /// <returns>指定的行号</returns>
        public static DataGridRow GetRow(this DataGrid dataGrid, int rowIndex)        
        {
            DataGridRow rowContainer = (DataGridRow)dataGrid.ItemContainerGenerator.ContainerFromIndex(rowIndex);
            if (rowContainer == null)
            {
                dataGrid.UpdateLayout();
                dataGrid.ScrollIntoView(dataGrid.Items[rowIndex]);
                rowContainer = (DataGridRow)dataGrid.ItemContainerGenerator.ContainerFromIndex(rowIndex);
            }
            return rowContainer;
        }

        /// <summary>
        /// 获取父可视对象中第一个指定类型的子可视对象
        /// </summary>
        /// <typeparam name="T">可视对象类型</typeparam>
        /// <param name="parent">父可视对象</param>
        /// <returns>第一个指定类型的子可视对象</returns>
        public static T GetVisualChild<T>(Visual parent) where T : Visual
        {
            T child = default(T);
            int numVisuals = VisualTreeHelper.GetChildrenCount(parent);
            for (int i = 0; i < numVisuals; i++)
            {
                Visual v = (Visual)VisualTreeHelper.GetChild(parent, i);
                child = v as T;
                if (child == null)
                {
                    child = GetVisualChild<T>(v);
                }
                if (child != null)
                {
                    break;
                }
            }
            return child;
        }
    }
}
```

### DataGridComboBoxColumn绑定的数据无效

参考：[WPF使用DataGridComboBoxColumn完成绑定 - Lekko.Li - 博客园 (cnblogs.com)](https://www.cnblogs.com/lekko/archive/2012/11/23/2784789.html)

简单说明就是，DataGrid的列并没有数据上下文，所以DataGridTemplateColumn中的ComoBox从未添加到“Visual Tree（可视化树）”中。只要Grid绘制了单元，并且得到了数据上下文后，就能正常地使用ItemsSource属性来完成绑定了。

```c#
<DataGridComboBoxColumn Header="ComboBox模式（修正）">
    <DataGridComboBoxColumn.EditingElementStyle>
        <Style TargetType="ComboBox">
            <Setter Property="ItemsSource" Value="{Binding Path=SelectionList,ElementName=this}" />
            <Setter Property="SelectedValue" Value="{Binding Path=Value}" />
        </Style>
    </DataGridComboBoxColumn.EditingElementStyle>
</DataGridComboBoxColumn>
```

这样，数据能够正常地同步了，但是如果不点中对应单元格，ComboBox就不会显示出来，只有点中了才显示，继续参考资料，问题原因是上面只设置了EditingElementStyle（编辑时样式），所以在选中编辑时就会出现ComboBox，要想一直显示，还得设置ElementStyle，使它和EditingElementStyle一样就行了：

```c#
<DataGridComboBoxColumn.ElementStyle>
    <Style TargetType="ComboBox">
        <Setter Property="ItemsSource" Value="{Binding Path=SelectionList,ElementName=this}" />
        <Setter Property="SelectedValue" Value="{Binding Path=Value}" />
    </Style>
</DataGridComboBoxColumn.ElementStyle>
```

## TreeView控件

### 启动的时候默认选择第一个结点

问题描述：TreeView控件不具有SelecedItem 和 SelectedIndex 属性，其内部元素的选中特性由TreeViewItem 的 IsSeleced 属性控制。默认情况下启动时，TreeView不存在任何选中项，这往往不是我们想要的，用户更多地是希望启动时默认选择第一个节点，使得界面不至于以空白形式呈现。

**第一种方式**：

XAML:

```xaml
<TreeView.ItemContainerStyle>
    <Style TargetType="{x:Type TreeViewItem}">
        <Setter Property="IsSelected" Value="{Binding IsSelected}"/>
    </Style>
</TreeView.ItemContainerStyle>
```

MVVM property:

```c#
private bool isSelected;
public bool IsSelected
{
    get { return isSelected; }
    set
    {
        isSelected = value;
        OnPropertyChanged("IsSelected");
    }
}
```

View Model

```c#
// 首个节点
Node topNode = new Node();
topNode.IsSelected = true;
// 其他子节点
child.IsSelected = false;
```

**第二种方式**：

1.TreeView由TreeViewItem构成，TreeViewItem封装了自定义的数据对象，这个TreeViewItem称为container。
2.要选中某个节点，必须通过这个节点的TreeViewItem.Focus()或者TreeViewItem.isSelected=true这两个方法之一来设置选中状态。
3.那么要通过已知的自定义对象的某个数据（比如Id或者DisplayName的）来设置对应节点选中，就必须获得封装这个自定义对象的TreeViewItem。
4.获得封装自定义对象的TreeViewItem，可以通过father_treeviewItem.ItemContainerGenerator.ContainerFromItem(node)来获得。
5.father_treeviewItem必须是要选中的自定义对象对应的节点 的 上一个父节点 的 TreeViewItem。

```c#
public void SelectNodeById(int i)//根据ID选中节点
{
   //tv是TreeView对象实例化后的名称
   //depttreenode是自定义数据对象，对应一个节点的数据
   //i为自定义数据对象的id属性
   TreeViewItem tvi = tv.ItemContainerGenerator.ContainerFromItem(tv.Items[0]) as TreeViewItem;
   GoDeepFindNode(i, tvi);
 }
public void GoDeepFindNode(int i,TreeViewItem t)//i为节点中自定义对象的属性ID
{
   foreach (depttreenode node in t.Items)
   {
       TreeViewItem tvi = t.ItemContainerGenerator.ContainerFromItem(node) as TreeViewItem;
       if (node.id == i)
       {
          tvi.Focus();
          break;
       }
       else
       {
          GoDeepFindNode(i, tvi);
       }
   }
}
```

## 数据绑定

## TreeView/ListView 实时更新

如果数据源使用的是 List 数组，直接操作这种类型的数据，界面是不会同步更新的。

在这里建议使用

```C#
new ObservableCollection<ScanCollection>();
```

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

## Style样式

慎用未指定的key的style样式

```xml
    <!--TextBlock-->
    <Style TargetType="{x:Type TextBlock}">
        <Setter Property="VerticalAlignment" Value="Center"></Setter>
        <Setter Property="Height" Value="25"></Setter>
    </Style>
```

例如ComBox是一种复合控件，里面内置了 TextBlock，如果此时这么写，会造成Combox内置的TextBlock的属性也被更改，导致高度不对。

## 零散知识点

### 获取控件的子对象

```c#
private static List<T> GetChildObjects<T>(DependencyObject obj) where T : FrameworkElement
{
    if (obj == null)
    {
        return null;
    }

    DependencyObject child = null;
    List<T> childList = new List<T>();

    for (int i = 0; i <= VisualTreeHelper.GetChildrenCount(obj) - 1; i++)
    {
        child = VisualTreeHelper.GetChild(obj, i);

        if (child is T)
        {
            childList.Add((T)child);
        }
        childList.AddRange(GetChildObjects<T>(child));
    }
    return childList;
}
```

### 在控制台中启动窗口

```c#
class Program
{
    private static Thread _thread;
    static void Main(string[] args)
    {
        _thread = new Thread(TestClass.Show);
        _thread.SetApartmentState(ApartmentState.STA);//设置为 STA 才能操做UI
        _thread.Start();
        Console.ReadLine();
        }
}
```

## 界面设计原则？

这里设计的原则是自己定义的。

每个界面必须有一个自己的Model类

Model中包涵所用的数据源，一般通用为 Object 类

Model类中的其他数据，都是用来辅助界面展示的

**目的**：

这么设计目的，就是为了核心数据类中，不要夹杂这界面中的数据
