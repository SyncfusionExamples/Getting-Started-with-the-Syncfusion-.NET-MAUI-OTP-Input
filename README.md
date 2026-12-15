# Getting Started with the Syncfusion .NET MAUI OTP Input

This sample demonstrates how to configure and display the Syncfusion .NET MAUI OTP Input (`SfOtpInput`) control in a .NET MAUI application.

## Prerequisites

- .NET 11 SDK with the .NET MAUI workload installed.
- NuGet packages:
  - `Syncfusion.Maui.Core`
  - `Syncfusion.Maui.OtpInput`

## Register the Syncfusion Handler

In `MauiProgram.cs`, import `Syncfusion.Maui.Core.Hosting` and call `ConfigureSyncfusionCore()` on the `MauiAppBuilder`:

```csharp
using Syncfusion.Maui.Core.Hosting;

public static class MauiProgram
{
    public static MauiApp CreateMauiApp()
    {
        var builder = MauiApp.CreateBuilder();
        builder
            .UseMauiApp<App>()
            .ConfigureSyncfusionCore()
            .ConfigureFonts(fonts =>
            {
                fonts.AddFont("OpenSans-Regular.ttf", "OpenSansRegular");
                fonts.AddFont("OpenSans-Semibold.ttf", "OpenSansSemibold");
            });

        return builder.Build();
    }
}
```

## Import the Namespace and Add the Control

In `MainPage.xaml`, add the `Syncfusion.Maui.OtpInput` XML namespace and add `SfOtpInput`:

```xml
<ContentPage x:Class="GettingStartedOtpInput.MainPage"
             xmlns="http://schemas.microsoft.com/dotnet/2021/maui"
             xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
             xmlns:otp="clr-namespace:Syncfusion.Maui.OtpInput;assembly=Syncfusion.Maui.OtpInput">

    <VerticalStackLayout Padding="30" Spacing="20" VerticalOptions="Center">
        <Label Text="Enter the 4-digit code" HorizontalOptions="Center" />
        <otp:SfOtpInput x:Name="otpInput"
                        Length="4"
                        HorizontalOptions="Center" />
    </VerticalStackLayout>

</ContentPage>
```

## Run the Sample

Open `GettingStartedOtpInput/GettingStartedOtpInput.slnx` or run:

```sh
dotnet build GettingStartedOtpInput/GettingStartedOtpInput.csproj -f net11.0-windows10.0.19041.0
```
