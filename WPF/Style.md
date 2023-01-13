# Style

## Style 样式

慎用未指定的key的style样式

```xml
    <!--TextBlock-->
    <Style TargetType="{x:Type TextBlock}">
        <Setter Property="VerticalAlignment" Value="Center"></Setter>
        <Setter Property="Height" Value="25"></Setter>
    </Style>
```

例如ComBox是一种复合控件，里面内置了 TextBlock，如果此时这么写，会造成Combox内置的TextBlock的属性也被更改，导致高度不对。