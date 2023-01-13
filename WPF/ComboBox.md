# ComboBox

## ComboBox 控件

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
