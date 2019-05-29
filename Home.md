## What is XLogger?
XLogger is an open source, cross-platform logging library for .NET.

XLogger goal is not to compete with other existing libraries, but to offer a tool without bureaucratic templates, easy configuration and extreme extensibility through the use of adapters, allowing you to persist your data in different ways or even create your own adapter.

With XLogger, you can use only one adapter or create a hub composed of multiple adapters, writing simultaneously to all of them.

## Extensions

XLogger has some useful extensions:

| Package | Nuget |
| ------- | ----- |
| [XLogger.Microsoft.Extensions.DependencyInjection](https://github.com/andreluizsecco/XLogger.Microsoft.Extensions.DependencyInjection) | [![NuGet](https://img.shields.io/nuget/v/XLogger.Microsoft.Extensions.DependencyInjection.svg?style=flat-square&label=nuget)](https://www.nuget.org/packages/XLogger.Microsoft.Extensions.DependencyInjection/)|
| [XLogger.AspNetCore](https://github.com/andreluizsecco/XLogger.AspNetCore) | [![NuGet](https://img.shields.io/nuget/v/XLogger.AspNetCore.svg?style=flat-square&label=nuget)](https://www.nuget.org/packages/XLogger.AspNetCore/) |

## Adapters

As mentioned earlier, extensibility is one of the main pillars of XLogger. We currently have the following adapters:

| Package | Description | Nuget |
| ------- | ----------- | ----- |
| [XLogger.Adapters.Console](https://github.com/andreluizsecco/XLogger.Adapters.Console) | Write logs in the console | [![NuGet](https://img.shields.io/nuget/v/XLogger.Adapters.Console.svg?style=flat-square&label=nuget)](https://www.nuget.org/packages/XLogger.Adapters.Console/) |
| [XLogger.Adapters.MongoDB](https://github.com/andreluizsecco/XLogger.Adapters.MongoDB) | Write and read logs in the MongoDB database | [![NuGet](https://img.shields.io/nuget/v/XLogger.Adapters.MongoDB.svg?style=flat-square&label=nuget)](https://www.nuget.org/packages/XLogger.Adapters.MongoDB/) |

## How to Use
Check the our Wiki: [https://github.com/andreluizsecco/XLogger/wiki/get-started](https://github.com/andreluizsecco/XLogger/wiki/get-started)

## Roadmap
Check the next releases in our complete roadmap: [https://github.com/andreluizsecco/XLogger/wiki/roadmap](https://github.com/andreluizsecco/XLogger/wiki/roadmap)