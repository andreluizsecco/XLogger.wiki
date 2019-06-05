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

If you want to create a logger hub use the namespace ```XLogger```.

Create a ```LoggerHub``` object and add the **Console** adapter through the ```AddConsole()``` extension method.

```csharp
using XLogger;
...
var logger = new LoggerHub()
    .AddConsole();
```

If you want to directly use the Adapter Logger, use the namespace ```XLogger.Adapters.Console```.

Create a ```ConsoleLogger``` object.

```csharp
using XLogger.Adapters.Console;
...
var logger = new ConsoleLogger();
```

Use some of the methods available to write your log based on the following event levels:

**```Trace```** - Verbose status, such as progress or success messages.

**```Debug```** - Internal events that are most useful to debug an application.

**```Information```** - Events that pass information messages.

**```Warning```** - Events that provide forewarning of potential problems.

**```Error```** - Events that indicate problems, but in a category that does not require immediate attention.

**```Critical```** - Critical errors causing complete failure of the application.

```csharp
//Trace level
logger.Trace("Authorized login for user 'John'");

//Debug level
logger.Debug("Executing action 'HomeController.Index'");

//Information level
logger.Information("Hello World!");

//Warning level
logger.Warning("Unexpected behavior.");

//Error level
var ex = new Exception("Simulated exception!");
logger.Error("Oops! An error has occurred", ex);

//Critical level
var ex = new Exception("Critical exception!");
logger.Critical("Critical error!", ex);
```
