# BooleanToVisibilityConverter class
Represents the converter that converts Boolean values to and from inverse Boolean values.


## Exsample of use
`XAML`
```xml
  <Window.Resources>
    <ResourceDictionary>
       <utility:InverseBooleanConverter x:Key="InverseBooleanConverter" />
    </ResourceDictionary>
  </Window.Resources>

  <Grid>
    .....
    <CheckBox IsChecked="{Binding IsEnabled, Converter={StaticResource InverseBooleanConverter}" Content="Disable" />
  </Grid>
```