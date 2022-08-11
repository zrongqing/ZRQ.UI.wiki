# WPF-DataValidation

zrq: 一些关于wpf数据验证的资料

## 相关资料

[youtube-1](https://www.youtube.com/watch?v=5KF0GGObuAQ)\
[microsoft-如何：实现绑定验证](https://docs.microsoft.com/en-us/dotnet/desktop/wpf/data/how-to-implement-binding-validation?view=netframeworkdesktop-4.8)\
[stackoverflow](https://stackoverflow.com/questions/19539492/implement-validation-for-wpf-textboxes)
[System.ComponentModel.DataAnnotations](https://docs.microsoft.com/en-us/dotnet/api/system.componentmodel.dataannotations?view=net-6.0)
[提供Behavior自定义相应效果](https://blog.csdn.net/SQWH_SSGS/article/details/113662688)

对于数据验证, 大概有以下几种形式

- ValidationRule
- Implementation of INotifyDataErrorInfo
- Implementation of IDataErrorInfo

其中 ValidationRule 目前又分为

- 默认 ValidationRule
- 自定义 ValidationRule
- 库 System.ComponentModel.DataAnnotations 通过反射来实现

具体代码看 [github](https://github.com/zrq-github/dotnet-framework/tree/main/ZRQ.WPF.Sample) 对应的仓库

## 简单介绍

**Validation_ByException**:\
直接通过异常来进行验证, 如果是没有其他徐需求的话, 是比较省事简单的.\
可以主动抛出来异常, 抛出异常后, 就不会被赋值.\

**Validation_ByDataErrorInfo**:\
通过继承 IDataErrorInfo 来实现, 根据调试来看, IDataErrorInfo的调用是在 Get 之后?
属性值已经就被修改了, 有一定的局限性?

**Validation_ByCustom**:\
说明自定义 ValidationRule 的如何创建和使用的

**Validation_ByAnnotations**:\
对 System.ComponentModel.DataAnnotations 库的一个引用, 通过扩展属性来完成一些操作

**Validation_ByINotifyDataErrorInfo**:\
也是用 System.ComponentModel.DataAnnotations 这个库的一些机制.
不过呢, 用这个接口可以实现一些异步验证的操作逻辑.

最后的最后, 我们如何通过确定按钮来判断, 哪些控件是验证错误的.

```C#
MessageBox.Show(System.Windows.Controls.Validation.GetErrors(this.tb_Username)[0].ErrorContent.ToString());
```

就我目前所测试结果, ValidatesOnDataErrors ValidatesOnExceptions ValidatesOnNotifyDataErrors 这三者都能拿到Erroes的错误信息?

## 推荐写法

就目前来说, 大致推荐两种写法:

**第一种**:

可以参考 Validation_ByCustom 这个项目

一个 TextBox 例子

```xml
<TextBox Validation.ErrorTemplate="{StaticResource errorTemplate}">
    <TextBox.Text>
        <Binding Path="Username"
                 ValidatesOnDataErrors="True"
                 UpdateSourceTrigger="PropertyChanged">
            <Binding.ValidationRules>
                <local:MinimumCharacterRule MinimumCharacters="5" />
            </Binding.ValidationRules>
        </Binding>
    </TextBox.Text>
</TextBox>
```

```C#
public class MinimumCharacterRule : ValidationRule
{
    public int MinimumCharacters { get; set; }
    public override ValidationResult Validate(object value, CultureInfo cultureInfo)
    {
        string charString = value as string;
        if (charString.Length < MinimumCharacters)
            return new ValidationResult(false, $"User atleast {MinimumCharacters} characters.");
        return new ValidationResult(true, null);
    }
}
```

Validation.ErrorTemplate: 验证的错误模板, 可以执行错误的展现样式\
Binding.ValidationRules: 绑定的一系列验证规则\
local:MinimumCharacterRule: 是自定义规则\
ValidatesOnDataErrors: 如果不使用 Behavior 自定义响应效果 这个参数在这里不是必须的.



**第二个例子**:

具体参考 Validation_ByINotifyDataErrorInfo 这个项目\
需使用库 System.ComponentModel.DataAnnotations.dll

## 一些问题

- 对于自定义异常, 如果写在了xaml中,如果验证失败,是不会调用set方法的.
