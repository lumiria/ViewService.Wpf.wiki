# EnumToBooleanConverter class
Represents the converter that converts any enumeration values to and from boolean values.

## Properties
| Property | Description |
| ------------- | ------------- |
| WhenMatch | Gets or sets a boolean value when the enumeration value matches. The default is true.|
| WhenNoMatch | Get or sets a boolean value when the enumeration value no matches. The default is false.|

## Exsample of use
`XAML`
```xml
  <Window.Resources>
    <ResourceDictionary>
       <utility:EnumToBooleanConverter x:Key="EnumToBooleanConverter" />
    </ResourceDictionary>
  </Window.Resources>

  <Grid>
    .....
    <RadioButton Content="One" IsChecked="{Binding EnumValue, Mode=TwoWay, Converter={StaticResource EnumToBooleanConverter}, ConverterParameter=One}" />
    <RadioButton Content="Two" IsChecked="{Binding EnumValue, Mode=TwoWay, Converter={StaticResource EnumToBooleanConverter}, ConverterParameter=Two}" />
    <RadioButton Content="Three" IsChecked="{Binding EnumValue, Mode=TwoWay, Converter={StaticResource EnumToBooleanConverter}, ConverterParameter=Three}" />
  </Grid>
```
`C#`
```csharp
internal enum NumberEnum
{
    One,
    Two,
    Three
}

internal sealed class ViewModel : ...
{
    ....
    public NumberEnum EnumValue
    {
        get => ...
        set => ...
    }
}
```