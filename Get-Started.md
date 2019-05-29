## Installing
The core logging package is [XLogger](https://www.nuget.org/packages/XLogger/).

To get started, you must install it along with one of the available adapters:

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


**PS:** If you are using .NET Core / ASP.NET Core consider using the extensions mentioned [here](https://github.com/andreluizsecco/XLogger/wiki), they make it easier to use XLogger in conjunction with the native Logging API.

## How to Use

In the examples in this section, you will see basic functionality. For more detailed and specific examples of each adapter, see the list below.

...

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