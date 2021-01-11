# BooleanToVisibilityConverter class
Represents the converter that converts Boolean values to and from Visibility enumeration values.

The difference from [BooleanToVisibilityConverter](https://docs.microsoft.com/en-us/dotnet/api/system.windows.controls.booleantovisibilityconverter?view=net-5.0) is that it can be customized with the WhenTrue / WhenFalse properties.


## Properties
| Property | Description |
| ------------- | ------------- |
| WpenTrue | Gets or sets the Visibility value when the Boolean value is true. The default is Visibility.Visible.|
| WhenFalse | Get or sets the Visibility value when the Boolean value is false. The default is Visibility.Collapsed.|