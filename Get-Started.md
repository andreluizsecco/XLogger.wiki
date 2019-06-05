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


<span style="color:red">**IMPORTANT:**</span> If you are using .NET Core / ASP.NET Core consider using the extensions mentioned [here](https://github.com/andreluizsecco/XLogger/wiki), they make it easier to use XLogger in conjunction with the native Logging API.

## How to Use

In the examples in this section, you will see basic functionality. For more detailed examples, using the extensions and specific adapters, see the list below.

* [Using XLogger with ASP.NET Core](https://github.com/andreluizsecco/XLogger.AspNetCore/wiki/get-started)
* [Configuring and using the Console Adapter]()
* [Configuring and using the MongoDB Adapter]()

### Using with LoggerHub

If you want to create a logger hub use the namespace ```XLogger```.

Create a ```LoggerHub``` object and add the **Console** adapter through the ```AddConsole()``` extension method.

```csharp
using XLogger;
...
var logger = new LoggerHub()
    .AddConsole();
```
**PS:** You can use more than one adapter connected to your hub, just install the adapter package and use the extension method to add it as shown in the following code.

```csharp
using XLogger;
...
var logger = new LoggerHub()
    .AddConsole()
    .AddMongoDB();
```

### Using with specific adapter

If you want to directly use the Adapter Logger, use the namespace ```XLogger.Adapters.Console```.

Create a ```ConsoleLogger``` object.

```csharp
using XLogger.Adapters.Console;
...
var logger = new ConsoleLogger();
```

### Writing logs

Use some of the methods available to write your log based on the following event levels:

| Log Level | Description |
| --------- | ----------- |
| **Trace** | Logs that contain the most detailed messages. These messages may contain sensitive application data. These messages are disabled by default and should never be enabled in a production environment. |
| **Debug** | Logs that are used for interactive investigation during development.  These logs should primarily contain information useful for debugging and have no long-term value. |
| **Information** | Logs that track the general flow of the application. These logs should have long-term value. |
| **Warning** | Logs that highlight an abnormal or unexpected event in the application flow, but do not otherwise cause the application execution to stop. |
| **Error** | Logs that highlight when the current flow of execution is stopped due to a failure. These should indicate a failure in the current activity, not an application-wide failure. |
| **Critical** | Logs that describe an unrecoverable application or system crash, or a catastrophic failure that requires immediate attention. |

```csharp
//Trace level
logger.Trace("Authorized login for user 'John'");

//Debug level
logger.Debug("Loaded hosting startup assembly TestApp");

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
Each of the above methods supports async operations.
