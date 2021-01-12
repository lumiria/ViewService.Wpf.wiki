# BooleanToVisibilityConverter class
Represents the converter that converts Boolean values to and from Visibility enumeration values.

The difference from [BooleanToVisibilityConverter](https://docs.microsoft.com/en-us/dotnet/api/system.windows.controls.booleantovisibilityconverter?view=net-5.0) is that it can be customized with the WhenTrue / WhenFalse properties.


## Properties
| Property | Description |
| ------------- | ------------- |
| WhenTrue | Gets or sets the Visibility value when the Boolean value is true. The default is Visibility.Visible.|
| WhenFalse | Get or sets the Visibility value when the Boolean value is false. The default is Visibility.Collapsed.|


## Exsample of use
`XAML`
```xml
  <Window.Resources>
    <ResourceDictionary>
       <utility:BooleanToVisibilityConverter x:Key="TrueToVisibleConverter" WhenFalse="Hidden" />
    </ResourceDictionary>
  </Window.Resources>

  <Grid>
    .....
    <Button Visivility="{Binding IsVisible, Converter={StaticResource TrueToVisibleConverter}">Run</Button>
  </Grid>
```