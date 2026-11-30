# Blazor Linear Gauge - Align First Tick with Axis Line

A sample Blazor application demonstrating how to align the first tick line with the start of the axis line in the [Blazor Linear Gauge](https://www.syncfusion.com/blazor-components/blazor-linear-gauge) component.

## Overview

This project showcases a practical technique for fine-tuning the appearance of the Blazor Linear Gauge. By leveraging JavaScript interop and the gauge's SVG rendering capabilities, you can programmatically adjust tick line positions to achieve custom layouts that may not be available through standard component configuration alone.

The sample uses the Blazor Linear Gauge component with customization applied during the component's [Loaded](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.LinearGauge.LinearGaugeEvents.html#Syncfusion_Blazor_LinearGauge_LinearGaugeEvents_Loaded) event, ensuring proper alignment after the gauge renders.

## Features

- **Blazor Linear Gauge Component** - Production-ready gauge with smooth animations and responsive design
- **Tick Line Repositioning** - Practical technique to align first major tick with axis line start without workarounds
- **Horizontal Gauge Orientation** - Demonstrates horizontal layout with opposed axis position for alternative data visualization
- **Configurable Tick Marks** - Major ticks (20-unit intervals) and minor ticks (10-unit intervals) for granular value display
- **Dynamic Pointer Rendering** - Animated bar-type pointer with customizable color, width, and positioning
- **Event-Driven Customization** - Leverages Blazor's `Loaded` event for reliable post-render customization

## Prerequisites

* [.NET SDK 10.0](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) or later
* [Visual Studio 2026](https://visualstudio.microsoft.com/downloads/) or [Visual Studio Code](https://code.visualstudio.com/)

## How to run the project

**Visual Studio 2026**:

* Checkout this project to a location in your disk.
* Open the project (`LinearGaugeAxisLineSample.csproj`) file.
* Restore the NuGet packages.
* Run the project.

**Visual Studio Code**:

* Clone or download this repository.
* Open the repository folder in Visual Studio Code.
* Open the integrated terminal.
* Ensure that you are in the repository root directory where the `LinearGaugeAxisLineSample.csproj` file is located.
* Restore the project dependencies:

```bash
dotnet restore
```

* Run the application:

```bash
dotnet run
```

Open the URL displayed in the terminal after the application starts.

## References

**Documentation** - https://help.syncfusion.com/chart-sdk/blazor/linear-gauge/axis

**Online examples** - https://blazor.syncfusion.com/demos/linear-gauge/default-functionalities?theme=fluent2