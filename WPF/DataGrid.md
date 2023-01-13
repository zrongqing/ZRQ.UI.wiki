# DataGrid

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
