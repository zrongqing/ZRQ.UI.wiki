# TreeView

## TreeView 控件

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
