This document aims to provide an overview of the solution, high-level concepts and how things are wired up.

## The Solution

The solution is mainly divided into the following projects:

![Solution Screenshot](image3.png)

### `Apps`

This solution folder contains applications (executables).

#### `NetPad.Apps.App`

This is the "main" app. It includes two components: the .NET web app backend, and the JavaScript SPA UI.

The .NET app does all of the heavy lifting like session management, executing scripts, scaffolding database connections...etc. The .NET app also serves the JS app.

The NetPad UI can run in a number of different environments, called "shells":

- **Web Browser:** The NetPad UI can be hosted as a web app and accessed from any browser.
- **Electron:** NetPad can be packaged as an Electron desktop app.
- **Tauri:** NetPad can be packaged as a [Tauri](https://v2.tauri.app/) desktop app.

Some features require NetPad components to interface with the shell (ex. windowing features). Since every shell works differently, this interaction is abstracted. When the .NET app starts, an argument is supplied to tell it which shell implementation it should use. Each shell implementation is in a separate assembly in the `Apps` solution folder, named `NetPad.Apps.Shells.*`.

#### `NetPad.Apps.Shells.Web`

The shell implementation for the web (browser) shell. This is the default shell if no other shell is selected at startup.

#### `NetPad.Apps.Shells.Electron`

The shell implementation for the Electron shell.

##### How is the app started using this shell?

When the Electron app starts it opens an IPC socket that is used for .NET-to-Electron communication. The Electron app then starts the .NET app, passing it the socket port it should connect to. Once the .NET app starts, it tells Electron to create the main window. This is powered by [Electron.NET](https://github.com/ElectronNET/Electron.NET).


#### `NetPad.Apps.Shells.Tauri`

The shell implementation for the Tauri shell.

##### How is the app started using this shell?

When the Tauri app starts it the .NET app, passing it the `--tauri` argument. It then waits for the .NET app to become available and then loads the SPA from the .NET app into its main window's WebView.

#### `NetPad.Apps.ScriptHost`

This process is used by the `ClientServerExecutionModel` to run a compiled user's script. It is started, and managed, by the .NET backend, and is not meant to be started manually by users.

#### `NetPad.Apps.Shells.Common`

As the name suggests, this project contains code that all other shells, and the main ASP.NET app depend on. Some notable components included in this project:

- Interfaces that are implemented by each shell project discussed previously
- Implementations for some interfaces defined in `NetPad.Runtime` (the project with most of the core functionality) like an implementation of the `ISettingsRepository`
- All the Commands/Queries (use cases) the application handles

### `Core/NetPad.Runtime`

This is the main core library that contains most of NetPad's functionality.

### `External`

This solution folder contains projects that were developed to provide functionality for NetPad but written with the intention of publishing them separately as NuGet packages.

#### `O2Html`

A fast HTML serializer for .NET objects and values. It is what powers the `Dump()` method.

#### `OmniSharp.NET`

This library is used to start and interact with an OmniSharp server instance. OmniSharp has little to no documentation and it was a real challenge figuring out how to get it to work. It provides an easy to use interface and abstracts the complexity of starting and interacting with OmniSharp.

### `Plugins`

This solution folder contains plugins for NetPad. The current plugin system is quite sparse and should be improved before building any more plugins.

#### `NetPad.Plugins.OmniSharp`

The bridge between NetPad and OmniSharp. This plugin has a UI component that is in `Apps/NetPad.Apps.App/App/src/core/@plugins/omnisharp`.





<!-- 
- `Apps`: Contains client (frontend) apps
  - `NetPad.Apps.App`: This is the GUI app. It includes an ASP.NET backend that does most of the heavy lifting. The front end is  .NET Web App that enables interacting with NetPad's backend over HTTP and WebSockets. It offers an Electron and a browser web interface.
- `Core`: The "NetPad Backend". These libraries are meant to represent the core of NetPad's functionality. They have minimal dependencies on external packages, and don't have any dependencies to any other libraries outside of the `Core` folder. They are meant to be shared across different client apps.
  - `NetPad.Domain`: This contains the core domain model of NetPad. This has no dependencies on any other libraries through-out the solution. This library is meant to hold the bare minimum that can represent a NetPad application.
  - `NetPad.Application`: this contains higher level abstractions that call into `NetPad.Domain` to do things. This is the main entry point for a client application to interact with the NetPad backend.
  - `NetPad.Compilation`: this contains code centered around the parsing and compilation of code. "Code" can potentially mean more things than just "C#". Which is why it was structured in a way where more languages can be interoduced later.
  - `NetPad.Presentation`: this contains code that is responsible for representing script output in a number of different formats. For example, `NetPad.Apps.App` will want to represent script output as HTML to render it to users in the Electron/Web interface, so it would use an `HtmlPresenter` included in this library. Others might want to use a `TextPresenter`.
  - `ScriptRuntimes`
    - `NetPad.ExternalProcessScriptRuntime`:this is an implementation of a `IScriptRuntime` that uses the method of running a user's script as an external, standalone, process.
    - `NetPad.ExternalProcessScriptRuntime.Interface`: this is an abstraction of shared code that is needed by both the `NetPad.ExternalProcessScriptRuntime` library and the user's compiled assebly that's running that will reference this library.
    - `NetPad.InMemoryScriptRuntime`: this is another implementation of a `IScriptRuntime` that uses the method of running a user's script entirely in memory. *(NetPad does not use this implemenetation anymore)*




The general idea is to keep session and most of the control in the .NET backend. Even if the frontend client changes,
retaining all the control on the backend gives us the ability to switch to a full native UI later on without having to
recode all the application layer -->