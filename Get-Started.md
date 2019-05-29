## What is XLogger?
XLogger is an open source, cross-platform logging library for .NET.

XLogger goal is not to compete with other existing libraries, but to offer a tool without bureaucratic templates, easy configuration and extreme extensibility through the use of adapters, allowing you to persist your data in different ways or even create your own adapter.

With XLogger, you can use only one adapter or create a hub composed of multiple adapters, writing simultaneously to all of them.

## Extensions

XLogger has some useful extensions:

| Package | Description | Nuget |
| ------- | ----------- | ----- |
| [XLogger.Microsoft.Extensions.DependencyInjection](https://github.com/andreluizsecco/XLogger.Microsoft.Extensions.DependencyInjection) | Extensions for Microsoft.Extensions.DependencyInjection | [![NuGet](https://img.shields.io/nuget/v/XLogger.Microsoft.Extensions.DependencyInjection.svg?style=flat-square&label=nuget)](https://www.nuget.org/packages/XLogger.Microsoft.Extensions.DependencyInjection/)|
| [XLogger.AspNetCore](https://github.com/andreluizsecco/XLogger.AspNetCore) | Extension for easy integration with ASP.NET Core | [![NuGet](https://img.shields.io/nuget/v/XLogger.AspNetCore.svg?style=flat-square&label=nuget)](https://www.nuget.org/packages/XLogger.AspNetCore/) |

## Adapters

As mentioned earlier, extensibility is one of the main pillars of XLogger. We currently have the following adapters:

| Package | Description | Nuget |
| ------- | ----------- | ----- |
| [XLogger.Adapters.Console](https://github.com/andreluizsecco/XLogger.Adapters.Console) | Write logs in the console | [![NuGet](https://img.shields.io/nuget/v/XLogger.Adapters.Console.svg?style=flat-square&label=nuget)](https://www.nuget.org/packages/XLogger.Adapters.Console/) |
| [XLogger.Adapters.MongoDB](https://github.com/andreluizsecco/XLogger.Adapters.MongoDB) | Write and read logs in the MongoDB database | [![NuGet](https://img.shields.io/nuget/v/XLogger.Adapters.MongoDB.svg?style=flat-square&label=nuget)](https://www.nuget.org/packages/XLogger.Adapters.MongoDB/) |

## Installing
The core logging package is [XLogger](https://www.nuget.org/packages/XLogger/).

To get started, you must install it along with an adapter:

#### Nuget
```
Install-Package XLogger
Install-Package XLogger.Adapters.Console
```

#### .NET CLI
```
dotnet add package XLogger
dotnet add package XLogger.Adapters.Console
```


**PS:** If you are using .NET Core / ASP.NET Core consider using the extensions mentioned above, they make it easier to use XLogger in conjunction with the native Logging API.

## How to Use

If you want to create a logger hub use the namespace

```csharp
using XLogger;
```
Create a ```LoggerHub``` object and add the **Console** adapter through the ```AddConsole()``` extension method.

```csharp
var logger = new LoggerHub()
    .AddConsole();
```

Use some of the methods available to write your log based on the following event levels:

**```Trace```** - Verbose status, such as progress or success messages.

**```Debug```** - Internal events that are most useful to debug an application.

**```Information```** - Events that pass information messages.

**```Warning```** - Events that provide forewarning of potential problems.

**```Error```** - Events that indicate problems, but in a category that does not require immediate attention.

**```Critical```** - Critical errors causing complete failure of the application.

```csharp
logger.Information("Hello World!");
```


If you want to directly use the Adapter Logger, use the namespace

```csharp
using XLogger.Adapters.Console;
```
Create a ```ConsoleLogger``` object and use some of the methods available to write your log

```csharp
var logger = new ConsoleLogger();
logger.Information("Hello World!");
```