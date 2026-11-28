# Plugin.Maui.Rotatable

[![NuGet](https://img.shields.io/nuget/v/Plugin.Maui.Rotatable.svg?label=NuGet)](https://www.nuget.org/packages/Plugin.Maui.Rotatable/)
[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

A .NET MAUI plugin that exposes the device's current portrait or landscape orientation and notifies `INotifyPropertyChanged` subscribers when it changes.

## Features

- Detects whether the application is in portrait or landscape orientation.
- Raises property-change notifications when `IsPortrait` changes.
- Supports Android, iOS, Mac Catalyst, and Windows.
- Can be used by inheriting `RotatableImplementation` or through `Rotatable.Default`.
- Includes a `SetProperty` helper for derived view models.

## Installation

Install the package from NuGet:

```shell
dotnet add package Plugin.Maui.Rotatable
```

Or use the NuGet Package Manager in Visual Studio and search for `Plugin.Maui.Rotatable`.

## Supported platforms

| Platform | Minimum version |
|---|---:|
| Android | API 21 (Android 5.0) |
| iOS | 14.2 |
| Mac Catalyst | 14.0 |
| Windows | Windows 10 build 17763 |
| Tizen | 6.5 (optional) |

The package targets .NET 10 and requires .NET MAUI workloads for the relevant platforms.

## Usage

### Inherit in a view model

Inherit from `RotatableImplementation` to expose orientation-aware properties through data binding:

```csharp
using Plugin.Maui.Rotatable;

public partial class MainViewModel : RotatableImplementation
{
    private bool _isAvailable;

    public bool IsAvailable
    {
        get => _isAvailable;
        private set => SetProperty(ref _isAvailable, value);
    }

    public MainViewModel()
    {
        IsAvailable = true;
    }
}
```

`IsPortrait` is read-only and raises `PropertyChanged` when the device orientation changes:

```csharp
if (Rotatable.Default.IsPortrait)
{
    // The app is currently in portrait orientation.
}
```

### Bind in XAML

Use `IsPortrait` in a binding converter to customize layout for portrait and landscape orientations:

```xml
<ContentPage
    xmlns="http://schemas.microsoft.com/dotnet/2021/maui"
    xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
    xmlns:converters="clr-namespace:MyApp.Converters"
    xmlns:viewModels="clr-namespace:MyApp.ViewModels"
    x:Class="MyApp.MainPage"
    x:DataType="viewModels:MainViewModel">

    <ContentPage.BindingContext>
        <viewModels:MainViewModel />
    </ContentPage.BindingContext>

    <Grid>
        <Grid.ColumnDefinitions>
            <ColumnDefinition Width="*" />
            <ColumnDefinition Width="2*" />
            <ColumnDefinition Width="*" />
        </Grid.ColumnDefinitions>

        <Grid Padding="10" BackgroundColor="Red">
            <Grid.Column>
                <Binding Path="IsPortrait">
                    <Binding.Converter>
                        <converters:RotatableColumnConverter x:TypeArguments="x:Int32" />
                    </Binding.Converter>
                </Binding>
            </Grid.Column>
            <Grid.ColumnSpan>
                <Binding Path="IsPortrait">
                    <Binding.Converter>
                        <converters:RotatableColumnSpanConverter x:TypeArguments="x:Int32" />
                    </Binding.Converter>
                </Binding>
            </Grid.ColumnSpan>

            <Label
                Text="Customized for every orientation"
                HorizontalTextAlignment="Center"
                VerticalTextAlignment="Center"
                TextColor="White" />
        </Grid>
    </Grid>
</ContentPage>
```

### Static usage

`Rotatable.Default` provides a singleton implementation of `IRotatable`:

```csharp
bool isPortrait = Rotatable.Default.IsPortrait;
```

`Rotatable.Default` implements `IRotatable` but is not a view model itself. Bindable pages or view models should generally inherit `RotatableImplementation`.

## API

### `IRotatable`

```csharp
public interface IRotatable
{
    bool IsPortrait { get; }
    void InvokeProperty(string? propertyName);
}
```

| Member | Description |
|---|---|
| `IsPortrait` | Indicates whether the current orientation is portrait. |
| `InvokeProperty(propertyName)` | Raises `PropertyChanged` for a property name. |

### `RotatableImplementation`

The concrete implementation implements `IRotatable` and `INotifyPropertyChanged`. It provides:

- `IsPortrait`
- `InvokeProperty(string? propertyName)`
- `SetProperty<T>(ref T field, T newValue, string? propertyName = null)`

## Platform behavior

- Android and iOS/Mac Catalyst use `DeviceDisplay.MainDisplayInfoChanged`.
- Windows desktop applications use the main window's `SizeChanged` event. Windows phone/tablet form factors use `DeviceDisplay`.
- Android, iOS, and Mac Catalyst currently skip desktop form factors.
- The generic `net` implementation throws `NotSupportedException` for this plugin's properties because orientation tracking requires a platform-specific implementation.

## Sample

A complete sample application is available in [`samples/Plugin.Maui.Rotatable.Sample`](samples/Plugin.Maui.Rotatable.Sample).

Open `samples/Plugin.Maui.Rotatable.Sample.sln` and run the sample on a supported platform.

## Building

```shell
dotnet restore src/Plugin.Maui.Rotatable.sln
dotnet build src/Plugin.Maui.Rotatable.sln
```

Build the sample separately:

```shell
dotnet restore samples/Plugin.Maui.Rotatable.Sample.sln
dotnet build samples/Plugin.Maui.Rotatable.Sample.sln
```

## Contributing

Contributions are welcome. Please open an issue or submit a pull request for bugs, feature requests, or documentation improvements.

## License

This project is licensed under the [MIT License](LICENSE).
