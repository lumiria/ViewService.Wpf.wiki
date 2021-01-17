# EnumToVisibilityConverter class
 Represents the converter that converts any enumeration values to and from Visibility enumeration values.

## Properties
| Property | Description |
| ------------- | ------------- |
| WhenMatch | Gets or sets a Visibility enumeration value value when the enumeration value matches. The default is Visibility.Visible.|
| WhenNoMatch | Get or sets a Visibility enumeration value value when the enumeration value no matches. The default is Visivility.Collapsed.|


## Exsample of use
`XAML`
```xml
  <Window.Resources>
    <ResourceDictionary>
       <utility:EnumToVisibilityConverter x:Key="EnumToVisibleConverter" />
    </ResourceDictionary>
  </Window.Resources>

  <Grid>
    .....
    <StackPanel Orientation="Horizontal">
        <TextBlock Text="1" Visibility="{Binding EnumValue, Converter={StaticResource EnumToVisibleConverter}, ConverterParameter=One}" />
        <TextBlock Text="2" Visibility="{Binding EnumValue, Converter={StaticResource EnumToVisibleConverter}, ConverterParameter=Two}" />
        <TextBlock Text="3" Visibility="{Binding EnumValue, Converter={StaticResource EnumToVisibleConverter}, ConverterParameter=Three}" />
    </StackPanel>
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